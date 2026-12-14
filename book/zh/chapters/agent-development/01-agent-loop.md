# 第 4 部分　智能体辅助软件开发 {#agent-development}

!!! principle "工程原则"
    智能体说准备修复问题，实际做到了哪一步？**请它列出已执行的操作和观察到的结果。**命令输出能帮你区分事实与推测，决定下一步怎么做。

**第 4 部分的工作环境。**新建一个空目录。你需要编辑器、终端和带标准库的 Python 3。执行 `python3 --version` 确认版本。只需能读懂 Python 函数，并在文件所在目录运行命令。先保存 [orders.py](#agent-order-example)，再添加[测试](#agent-script-parity)。也可以先手动验证查询。

你负责维护同一连锁品牌下 Depot 和 Passage 两家门店的订单查询功能。Passage 的操作员提交了工单：“我查询了 A-17，屏幕显示‘待自提’，但顾客已经收到发货通知。”客服核对了记录，Passage 的 A-17 确实已发货。Depot 有**另一笔同号订单**，状态正是待自提。面对这条投诉和两个已知结果，你会先检查什么？

如果准备在自己的项目中实践，先看[智能体工作环境](#agent-harness)和[目录结构](#agent-project-records)。完成第一次改动后，判断[能否继续推进](#agent-entropy-routine)。用[检查清单](#agent-practice-checklist)评估现有做法。

## 智能体如何在代码仓库中工作 {#agent-loop}

要把修复任务交给智能体，可在 [Claude Code](https://code.claude.com/docs/en/overview)、[OpenCode](https://opencode.ai/docs/) 或其他智能体客户端中打开练习目录。允许它在该目录内工作并在本机运行 Python。示例只查询三笔虚构订单，能离线运行，无需门店凭据或生产数据库。代码已在 Python 3.12 下测试。

你设定目标并决定什么结果可以验收。模型提出下一步操作，例如定位查询函数。客户端检查权限，执行获准的命令，并把输出返回给模型。模型根据结果可以建议再做一次检查、向你提问或报告结果。[模型如何调用工具](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="模型提出下一步操作。客户端执行获准的命令并把结果返回给模型。问题和报告交给用户。"}
目标与验收标准
  |
  v
模型选择下一步 <-----------------------------+
  |                                          |
  +--> 向你提问或报告结果                    |
  |                                          |
  v                                          |
客户端检查权限                               |
  |                                          |
  +--> 执行获准命令 --> 返回输出 ------------+
```

!!! result-check "如何验证结果"
    先看第一条命令 `python3 --version`。输出和退出码能说明 Python 能否运行以及当前版本。要验证订单查询，还得用订单号单独运行一次查询。

## 亲手完成第一次检查 {#agent-first-observation}

!!! principle "工程原则"
    有缺陷的算法也可能碰巧答对一个用例。**选两个只有一项关键输入不同、预期结果也不同的用例。**这样就能看出程序是否用到了这项输入。

### 订单数据与可运行的 orders.py {#agent-order-example}

<span id="agent-index-example"></span>

先从**能正常工作的版本**入手，了解正确结果。随后在副本中改动一行，复现操作员报告的问题。`depot` 和 `passage` 标识操作员有权访问的两家门店。留意第三笔订单，保存的订单号两端都有空格。

| 门店 | 保存的号码 | 状态 |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | 待自提 |
| `passage` (Passage) | `A-17` | 已发货 |
| `depot` (Depot) | `" B-04 "` | 打包中 |

将可运行的示例保存为 `orders.py`。命令向 `find_status` 传入门店和订单号。函数返回门店和规范化后的订单号都匹配的第一条记录的状态。比较时，`number_key` 对输入和记录中的订单号都去掉首尾空白并统一大小写。找到订单时，命令输出状态并以代码 0 退出。否则输出“未找到订单”，以代码 1 退出。

```python
import argparse

ORDERS = [
    ("depot", "A-17", "待自提"),
    ("passage", "A-17", "已发货"),
    ("depot", " B-04 ", "打包中"),
]


def number_key(text):
    return text.strip().casefold()


def find_status(orders, store, number):
    key = number_key(number)
    for order_store, order_number, status in orders:
        if order_store == store and number_key(order_number) == key:
            return status
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--store", required=True)
    parser.add_argument("--number", required=True)
    args = parser.parse_args()
    status = find_status(ORDERS, args.store, args.number)
    if status is None:
        print("未找到订单")
        return 1
    print(status)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

!!! result-check "如何验证结果"
    根据表格预测两家门店的 A-17 各是什么状态。在正常版本上运行 `python3 orders.py --store depot --number A-17`，再把 `depot` 换成 `passage` 重新运行。逐一对照各自门店的记录核实输出。

### 定位缺陷并验证修复结果 {#agent-first-run}

!!! principle "工程原则"
    故障还无法复现，就很难判断修改是否有效。**改代码前先保存一个能复现故障的最小用例。**再次运行同一个用例就能看出修复的效果。

在你的工作副本 `orders.py` 中，从查询条件中删除 `order_store == store and`。向智能体传递操作员的请求：

> Passage的订单A-17已经发货，但查询结果显示为“待自提”。重现问题并修复查询。在编辑前后，将两个门店的指令和实际结果保存到Markdown日志`md_protocols/20261210T101500Z-order-status-claude.md`中。保留原始的订单记录。

在更改前后运行这些指令。你也可以独立于智能体来运行它们。

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

修复前，两次查询都找到编号为 A-17 的第一条记录。两条命令都输出“待自提”，退出码都是 0。对照正常版本检查改动，门店和订单号必须在同一条记录中同时匹配。重新运行两条命令。在 Bash 中，每条命令执行后立即运行 `echo $?` 查看它的退出码。

!!! result-check "如何验证结果"
    对比修复前后的结果。修复后，`depot` 仍应返回“待自提”，`passage` 应返回“已发货”。两条命令的退出码都应为 0。

## 智能体反复修改代码却未能解决问题时 {#agent-debug-hypotheses}

!!! principle "工程原则"
    智能体反复修改同一个模块，故障依然存在。**先暂停修改，跟踪同一个请求经过各模块时的输入和输出。**第一次偏离预期的位置能帮你决定下一步验证哪个假设。

想象一下，这项服务现在有了网页表单。命令行显示 Passage 的 A-17 为“已发货”，但操作员在屏幕上看到的仍然是“待自提”。智能体建议再次重新查询“`find_status`”。你已经得到了两种可能的解释：要么表单发送了错误的门店代码，要么它显示的是过时的结果。再次进行查询也无法确定究竟发生了什么。

!!! analogy "生活中的例子"
    你点了茶，端来的却是咖啡。点单条上写的是茶，店员放到取餐台上的也是茶。排查范围就缩小到了下一步。服务员从台上拿走了哪一杯，又送到了哪一桌？

> 暂停编辑。在测试表单中选择 Passage，并输入 A-17。对于同样的请求，记录表单发送的门店代码、API返回的状态以及屏幕上的状态，将其记录在你的 Markdown 会话日志中，路径为 `md_protocols/`。

假设请求中包含`passage`，而响应显示“已发货”。如果表单显示“待自提”，请让智能体追踪该响应所代表的含义。如果请求中已经包含`depot`，那么首先需要检查所选的门店是如何进入该请求的。 如果智能体只有终端访问权限，你可以在测试浏览器中捕获请求和响应。在此之前，问题仍然悬而未决。修复问题后，请按照操作员的步骤通过表单进行操作。

!!! result-check "如何验证结果"
    找出同一请求中最后一个正确值和第一个错误值。如果中间缺少记录，就在相应的模块边界补一次观测。

在这里，支持团队已经知道操作员应该看到什么内容。但如果某个订单不在选定的门店中，而没有人决定屏幕上应该显示什么内容，那么该如何处理呢？[选择方法](#agent-methods)
