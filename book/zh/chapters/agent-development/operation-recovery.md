# 在收到响应之前执行中断 {#agent-recovery}

在[任务日志](#agent-work-journal)中，你找到了该命令，并重复了查询订单的操作。现在考虑一个不同的请求。一位客户希望他们的包裹被保留更长时间，操作员批准了创建一张工单。你的智能体发送了请求，但失去了连接。日志显示请求已发送，但没有工单编号。 要求另一位智能体“完成工作”可能会生成第二张工单。你如何查明第一张工单的后续情况呢？

智能体的上下文包含了它在当前步骤中所看到的信息。日志记录了为什么操作员请求了扩展操作，这些信息对于新智能体来说非常重要。为了与服务进行交互以检查结果，程序需要**持久的操作状态**：包括键、参数以及最后的确认信息。在发送之前，请保存键，并在重启后将其保存在易于访问的位置。 这个示例使用了数据库文件。如果工作目录在进程结束后会消失，那么需要将状态保留在外部。 [一能钥匙如何运作](#tool-idempotency)

第一次练习中，服务创建了工单 `T17`。`X` 表示响应丢失。如果查询时服务无法确认工单是否已创建，结果就仍然未知。

```{.text .ascii-diagram role="img" aria-label="客户端在发送请求前保存 op-42。服务创建了 T17，但响应丢失。重启后，客户端用同一操作键查询并保存确认结果。"}
客户端                服务端
  |                       |
  | 保存 op-42            |
  |--- 创建 (op-42) ----->|
  |                       | T17
  |          X <-- 响应 --|
  |                       |
  | 重启                  |
  |--- 查询 (op-42) ----->|
  |<--------- T17 --------|
  | 保存 T17              |
```

## 运行两次，只创建一张工单 {#agent-recovery-exercise}

**在开始之前：** 请在一个新的目录下运行 `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`。版本号用于确认该模块是可用的。为每个场景使用独立的目录，这样每个场景都会拥有属于自己的日志文件。

对于这个可选示例来说，对 SQLite 表和事务有一定的了解会有所帮助。将 `recover_ticket.py` 保存在一个新的空目录中。一个 SQLite 数据库用于记录应用程序的日志，另一个则用于记录取货过程中的操作。会话处理了对订单 `passage / A-17` 的请求 `request-7`，并将 `op-42` 作为外部操作的键进行保存。在真实的系统中，不同的请求会对应不同的键。

这个示例会修复ID为`request-7`、`op-42`和`T17`的记录。这两个数据库都不会存储订单参数。`INSERT OR IGNORE`可以防止因唯一键而出现的重复插入，但不会检查参数是否匹配。在服务中，应该使用相同的键来存储这些记录，并拒绝使用不同的参数进行重复操作。

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("日志中没有此操作.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print("服务响应丢失。操作", operation, "等待核对。")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("尚未确认创建成功.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("服务已确认工单", receipt[0])
```

1. 运行 `python3 recover_ticket.py send`。该脚本会提交两个事务，并退出，同时输出示例代码75，其中响应信息丢失。对于此请求，`session.db` 包含一个键和一个空的结果字段。该工单已经存在于 `service.db` 中。
2. 在同一目录下运行 `python3 recover_ticket.py resume`。新的进程会读取键，向服务请求结果，然后报告 “服务已确认工单 T17。” 重复步骤 `resume`。工单编号保持不变，仍然只有一个工单。
3. 从一个全新的、空白的目录开始，直接运行 `resume`，指向同一个脚本。会看到“日志中没有此操作。”这样的提示。程序只会报告那些它有保存的键的请求。如果键存在，但服务无法确认结果，那么该操作将处于待处理状态，需要重新进行协调处理。
4. 在另一个空目录中，复制该脚本，并在顶层将 `raise SystemExit(75)` 插入到 `service = sqlite3.connect("service.db")` 之前。运行 `send`，删除已插入的行，然后运行 `resume`。预期输出为 “尚未确认创建成功”，退出 1。日志中已经包含了该键，但服务没有相关的工单。仅拥有该键并不能确保成功。

一旦获得确认，请将“The system of record returned T17 for op-42”添加到`md_protocols/`中的Markdown恢复日志中。现在可以将工单编号提供给操作员。如果客户后来询问订单的当前状态，请再次使用操作员的权限查询该状态。自创建工单以来，状态可能已经发生变化。

!!! analogy "生活中的例子"
    在付款后，收银员的收据立即用完了。收银员仍然记得交易编号，而支付系统也记录了支付结果。下一班收银员会使用这个编号来验证支付情况，并打印出确认单。上面写着“顾客前来付款”的说明，这解释了当时的状况，但既无法证明支付成功，也无法保证再次收费是安全的。
