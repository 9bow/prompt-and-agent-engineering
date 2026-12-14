# 在收到响应之前执行中断 {#agent-recovery}

!!! principle "工程原则"
    响应丢失后，无法确定服务是否已执行请求。**发送前持久化操作标识和参数。发生故障后，如果服务支持查询，就用原标识核对结果。**如果没有幂等性保证，重试可能导致重复操作。

在[任务日志](#agent-work-journal)中，你找到了该命令，并重复了查询订单的操作。现在考虑一个不同的请求。一位客户希望他们的包裹被保留更长时间，操作员批准了创建一张工单。你的智能体发送了请求，但失去了连接。日志显示请求已发送，但没有工单编号。 要求另一位智能体“完成工作”可能会生成第二张工单。你如何查明第一张工单的后续情况呢？

模型上下文包含智能体在当前步骤看到的信息。Markdown 日志说明了操作员为什么要申请延长保管期限。要向服务核实结果，程序还需要持久保存**操作状态**，包括操作标识、参数和最近一次确认。发送前保存操作标识，确保重启后还能读取。示例用数据库文件保存这些信息。如果进程退出时工作目录也可能消失，就把操作状态保存在目录之外。[幂等键的工作原理](#tool-idempotency)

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

这个可选练习需要了解 SQLite 的表和事务。把 `recover_ticket.py` 保存到一个新的空目录。一份 SQLite 数据库充当应用日志，另一份模拟自提点的业务系统。会话处理订单 `passage / A-17` 的申请 `request-7`，并保存外部操作标识 `op-42`。真实系统应为不同的申请分配不同的标识。

示例中的标识符 `request-7`、`op-42` 和 `T17` 都是固定值。两个数据库都省略了订单参数。`INSERT OR IGNORE` 能避免重复插入相同唯一键的记录，但不会比对参数。真实服务应将参数和操作标识一起保存，拒绝用同一标识提交不同的参数。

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

1. 运行 `python3 recover_ticket.py send`。脚本提交两笔事务后以退出码 75 结束，模拟响应丢失。此时 `session.db` 中已经保存了操作标识，结果字段仍为空，而 `service.db` 中已经有了工单。
2. 在同一目录下运行 `python3 recover_ticket.py resume`。新进程读取操作标识并向服务查询结果，输出“服务已确认工单 T17”。再次运行 `resume`，工单号应保持不变，服务中仍然只有一张工单。
3. 在另一个空目录中，指定同一脚本的路径，直接运行 `resume`。预期提示为“日志中没有此操作”。程序需要已保存的操作标识才能核对结果。若标识还在，但服务无法确认结果，就将操作保留为待核对状态。
4. 把脚本复制到另一个空目录。在 `service = sqlite3.connect("service.db")` 前插入一行 `raise SystemExit(75)`，不加缩进。运行 `send`，删除插入的那一行，再运行 `resume`。预期提示为“尚未确认创建成功”，退出码为 1。日志已保存操作标识，服务却还没有工单。仅凭标识无法确认操作成功。

运行 `resume` 后，分别在第 2 步和第 4 步使用的目录中执行以下命令，查看工单表。

```sh
python3 -c "import sqlite3; print(list(sqlite3.connect('service.db').execute('SELECT operation, ticket FROM tickets')))"
```

收到确认后，在 `md_protocols/` 的 Markdown 恢复日志中写下“业务系统为 op-42 返回了工单号 T17”。现在可以把工单号告知操作员。如果顾客稍后询问订单的当前状态，请用操作员的权限重新查询。自工单创建以来，订单状态可能已经改变。

!!! analogy "生活中的例子"
    在付款后，收银员的收据立即用完了。收银员仍然记得交易编号，而支付系统也记录了支付结果。下一班收银员会使用这个编号来验证支付情况，并打印出确认单。上面写着“顾客前来付款”的说明，这解释了当时的状况，但既无法证明支付成功，也无法保证再次收费是安全的。

!!! result-check "如何验证结果"
    第 1 步中，服务已创建工单，但响应丢失了。第 2 步中，再次运行 `resume` 应确认同一个工单号，表中仍应只有一行 `[('op-42', 'T17')]`。第 4 步中，操作在写入前中断，表为空（`[]`），客户端无法确认工单是否已创建。
