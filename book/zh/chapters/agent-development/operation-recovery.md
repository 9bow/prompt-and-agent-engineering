# 连接中断后如何查明操作结果 {#agent-recovery}

!!! principle "工程原则"
    智能体可能在服务已经保存了对象之后仍然无法响应创建请求。**在发送请求之前，需要记录其操作键和参数。如果出现故障，如果服务支持，可以使用原来的键来查询结果。**使用新的键重复发送请求可能会导致创建重复的对象。

想象一下，夜间构建失败的情况。一名工程师请求智能体打开一个支持工单。客户端发送了请求，但出现了超时问题。[智能体的工作日志](#agent-work-journal)记录了这次失败的情况，并记录了请求已经发送出去，但没有工单编号。该服务可能已经创建了工单，可能仍在处理该请求，或者可能根本就没有收到该请求。

**在运行之间需要保留的内容。** 使用 Markdown 日志来描述操作过程以及如何验证结果。应用程序还需要一个能够在重启后仍然保留的操作日志。记录任务 ID、操作键、约定的参数（项目、构建编号和故障描述）以及服务提供的最后确认信息。如果智能体的工作目录在会话结束时消失，请将操作日志存储在其他地方。

**接下来要让智能体查什么？** 查清服务怎样识别重复请求、在哪里能查询处理结果，以及服务会把键与工单的对应关系保留多久。只有当服务把使用同一键的重复请求视为同一次操作时，[幂等键](#tool-idempotency)才有用。

**在超时后决定如何继续操作。** 使用操作键查看相应的结果。按照表格中的第一行进行执行。每当有新信息到达时，重新开始执行流程。

| 失败后你所了解到的东西 | 下一步行动 |
| --- | --- |
| 服务确认已经创建了工单，且相关参数是正确的。 | 在应用程序日志中保存指定的工单编号。恢复操作已完成。 |
| 参数有所不同，保证期限已过期，不允许进行重试，或者无法确定重试是否安全。 | 停止自动重试操作。如果可能的话，请在不修改原有设置的情况下查看服务历史记录。请告知工程师你能够验证的内容。 |
| 该服务仍在处理请求中，或者检查功能暂时不可用。 | 将结果置为未解决状态。仅在规定的时间和尝试限制内重复进行状态检查。当达到任一限制时，请上报给工程师处理。 |
| 对账已完成，未找到任何工单。此时，合同允许进行重试，担保仍然有效，且仍有重试机会。 | 使用相同的操作键和参数重新发送原请求，再核实结果。 |
| 上述条件均不适用，或者你已经达到了未确认提交内容的限制次数上限。 | 记录下你对该请求的了解。如果结果未知，请注明。在工程师决定如何继续处理之前，不要发送请求。 |

假设状态查询服务暂时不可用，而幂等键已经过期。即使连接恢复，用原来的键重发请求也可能创建第二张工单。此时可以先只读查询历史记录。如果服务已经确认了工单号和参数，就没有理由等到键过期再处理。

通过工单标题进行搜索可能会发现之前构建过程中出现的类似问题。如果没有任何结果，并不能证明工单确实不存在，尤其是当搜索索引的响应速度较慢时。请准确报告你能确认的情况。

在这个示例中，服务创建了工单 `T17`。`X` 标记了丢失的响应。

```{.text .ascii-diagram role="img" aria-label="客户端在发送请求之前保存了 op-42。服务创建了 T17，但响应丢失了。重启后，客户端使用相同的键查询结果，并保存了确认信息。"}
客户端                 服务端
  |                       |
  | 保存 op-42            |
  |--- 创建 (op-42) ----->|
  |                       | T17
  |          X <-- 响应 -|
  |                       |
  | 重启                  |
  |--- 查询 (op-42) ----->|
  |<--------- T17 --------|
  | 保存 T17              |
```

## 如何在重启后找到原工单并避免重复创建 {#agent-recovery-exercise}

在这个练习中，一个脚本会生成一个关于构建失败的工单。在响应到达客户端之前，连接就中断了。在下次运行时，你可以恢复现有的工单编号，而无需再次发送创建请求。

**用于练习。** 在空目录中，运行 `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`。版本号可以确认该模块是可用的。为每个场景使用单独的目录，这样脚本就不会从之前的尝试中获取到 `session.db` 日志文件。

对于这个可选的练习，熟悉 SQLite 表和事务处理会有所帮助。将 `recover_ticket.py` 文件保存到空目录中。其中一个 SQLite 数据库用于存储应用程序的日志信息，另一个则用于存储问题跟踪信息。

**这三个标识符是如何相互关联的？** 假设在发送请求提交工单关于失败的夜间构建后，应用程序重新启动。

1. 应用知道请求 ID，`request-7`。它使用这个 ID 从 `session.db` 中检索操作键 `op-42`。应用在发送请求之前就已经保存了这个键。
2. 应用用操作键向服务查询结果。本例中，服务会在自己的数据库 `service.db` 里查找 `op-42`。
3. 如果工单存在，服务会返回指定的编号 `T17`。应用会将该编号与请求一起记录在 `session.db` 中。

为了演示响应丢失后如何恢复，脚本使用了三个固定标识符，省略了构建参数。实际部署时，每个新任务都要有独立的键。`INSERT OR IGNORE` 能避免用相同的唯一键重复插入，却不会比较两次提交的参数。服务端应把参数和键一起保存，如果后续请求沿用同一个键却更改了参数，就拒绝该请求。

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
    raise SystemExit("日志中没有此操作")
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
    raise SystemExit("尚未确认创建成功")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("服务已确认工单", receipt[0])
```

1. 运行 `python3 recover_ticket.py send`。脚本将操作键 `op-42` 写入应用日志 `session.db`，并在服务数据库 `service.db` 中创建工单 `T17`。随后，脚本以退出码 75 终止，模拟服务响应丢失。此时，应用日志中的工单号仍然为空。
2. 在同一目录下运行 `python3 recover_ticket.py resume`。新进程读取操作键，向服务查询结果，输出“服务已确认工单 T17”。再次运行 `resume`，仍会得到同一个编号，服务中也仍然只有一张工单。
3. 脚本使用相对路径打开 `session.db` 和 `service.db`，两个路径都从进程的工作目录开始解析。进入一个新的空目录，使用脚本的绝对路径运行同一脚本，并传入 `resume` 参数。程序会在这里创建一份空日志，提示“日志中没有此操作”。第 2 步的日志仍在原目录中。如果日志中有操作键，但服务无法确认结果，就应记下“尚未确认创建成功”。
4. 把脚本复制到另一个空目录。在 `service = sqlite3.connect("service.db")` 前面插入一行 `raise SystemExit(75)`，不要缩进。先运行 `send`，删掉刚插入的那行，再运行 `resume`。预期消息为“尚未确认创建成功”，退出码为 1。日志中虽然保存了操作键，服务端却没有这张工单。仅凭操作键无法确认创建成功。

运行 `resume` 后，检查两个目录中的工单表。先在第 2 步的目录中执行下面的命令，再到第 4 步的目录中执行一遍。

```sh
python3 -c "import sqlite3; print(list(sqlite3.connect('service.db').execute('SELECT operation, ticket FROM tickets')))"
```

在成功协调后，将相关信息记录在 `md_protocols/` 下的恢复日志中，说明服务已确认工单 `T17` 与操作 `op-42` 相关。如果工程师后来询问当前构建是否通过，请使用必要的权限从 CI 获取当前结果。工单编号仅证明该工单已被创建，但自那时起构建状态可能已经发生变化。

!!! analogy "生活中的类比"
    假设在注册课程时失去了网络连接，因此没有收到确认邮件。在参加课程之前，你请求组织者根据注册序号来查询你的首次注册信息。

!!! result-check "如何验证结果"
    在步骤 1 中，服务创建了一个工单，但对应的响应丢失了。在步骤 2 中，重复执行 `resume` 操作应该能够确认相同的工单编号。`service.db` 中的 `tickets` 表应该包含一个行，内容为 `[('op-42', 'T17')]`。在步骤 4 中，脚本在创建服务数据库中的工单之前就退出了。因此，该表仍然为空（`[]`），客户无法确认工单的创建情况。
