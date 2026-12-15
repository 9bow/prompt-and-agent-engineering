# 第四部分 智能体辅助软件开发 {#agent-development}

!!! principle "工程原则"
    假设智能体向你解释了它打算如何修复一个缺陷。怎样才能知道它实际做到了哪一步？**请它展示运行过的命令和执行结果**（例如订单状态查询命令和程序的响应）。根据输出来判断它是否已经复现了用户遇到的问题。

**这一部分怎么读？** 选择开发方法、准备代码仓库、评审改动和交接任务这几章都可以单独阅读。每章围绕一个实际的工程问题展开，用假想项目中的任务指令演示工作流程。动手练习提供了所需文件和预期结果，方便你在自己的电脑上复现。

**准备订单查询练习的工作目录。** 创建一个空目录。你需要一个编辑器、一个终端和带标准库的 Python 3。用 `python3 --version` 检查版本。你需要能读懂 Python 函数，并能在文件所在的目录中执行命令。先保存 [orders.py](#agent-order-example)，然后添加[测试文件](#agent-script-parity)。保留这两个文件，后面的验收和评审练习还会用到。你也可以手动检查查询结果。

假设你在维护一家连锁企业的订单查询系统。它有两家门店，分别叫 Depot 和 Passage。Passage 的操作员报告说：“我查了订单 A-17。屏幕上写的是‘待自提’，可顾客已经收到发货通知了。”客服核对记录后确认，Passage 的订单确实已经发货。Depot 有**另一张编号相同的订单**，那张订单的状态才是待自提。现在你有一份问题报告和两个已知的正确结果。应该从哪里查起？

如果你已经在给智能体分配开发任务，可以先[决定哪些技能要继续练习](#agent-core-skills)，再[检验自己是否理解了项目的改动](#agent-engineering-control)。学习新技术时，也可以[试着让智能体当导师](#agent-learning)。

在自己的项目中，可以先看[智能体的工作环境](#agent-harness)和[项目目录结构](#agent-project-records)。完成第一批修改后，判断[是否适合开始下一轮增量开发](#agent-entropy-routine)。你可以用[核对清单](#agent-practice-checklist)评估目前的开发方式。

## 智能体如何在代码仓库中工作 {#agent-loop}

要请智能体修复查询功能，可以用 [Claude Code](https://code.claude.com/docs/en/overview)、[OpenCode](https://opencode.ai/docs/) 或其他智能体客户端打开练习文件 `orders.py` 所在的目录。我们把与智能体的对话和对话期间它执行的操作合称为一次**智能体会话**。允许它访问该本地目录并运行 Python。使用这三张虚构订单做练习，无须联网、登录门店系统或访问生产数据库。示例代码已在 Python 3.12 上测试。

你来确定目标和期望的结果。模型提出下一步操作，例如定位查询函数。智能体客户端检查权限，执行获准的命令，再把输出交给模型。模型根据输出决定接下来是继续检查、向你提问，还是展示结果。[模型如何请求调用工具](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="该模型提出了下一步的行动方案。客户端执行一个被允许的命令，并将输出结果返回给模型。模型利用这些反馈来决定下一步该做什么。"}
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
  +--> 获准执行的命令 -----> 输出 -----------+
```

!!! result-check "如何验证结果"
    以第一个命令 `python3 --version` 为例。通过它的输出以及产生的代码，你可以判断 Python 是否正在运行，以及当前可用的版本是什么。为了获取关于搜索过程的信息，你需要按照特定的顺序来运行这个命令。

## 如何测试两家门店的订单查询功能 {#agent-first-observation}

!!! principle "工程原则"
    即使存在错误的算法，仍然可能会随机产生正确的答案。**选择两个请求，其中其中一个重要参数有所不同（例如，同一订单号，但响应结果不同的商店）。**这样，可以了解程序是否考虑到了这一特性。

### orders.py 查询程序与测试数据 {#agent-order-example}

<span id="agent-index-example"></span>

首先，需要启动**正确版本的订单搜索程序**。订单 A-17 存在于两家门店中，每笔订单都有不同的状态。接着，需要修改 `orders.py` 文件中的一行代码，这样搜索就会返回来自另一家门店的订单状态。`depot` 和 `passage` 分别是可供操作员访问的兩家门店的代码。同时也要注意第三笔订单的情况。收银员已经保存了它的编号，编号的末尾有空格。

| 门店 | 存储时的订单号 | 状态 |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | 待自提 |
| `passage` (Passage) | `A-17` | 已发货 |
| `depot` (Depot) | `" B-04 "` | 打包中 |

将下面这个能正常运行的示例保存为 `orders.py`。`main` 函数把订单列表、门店代码和订单号传给 `find_status`。查询函数找到门店和规范化后的订单号都匹配的第一条记录，就返回其状态。`number_key` 对输入和记录中的订单号执行相同的两步处理：去掉首尾空白字符，再统一大小写以便比较。查到订单时，命令输出订单状态并以退出码 0 结束。如果所选门店没有这笔订单，命令输出“未找到订单”，退出码为 1。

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
    先根据订单表预测两家门店的操作员分别应看到 A-17 的什么状态。使用正常版本的 `orders.py`，运行 `python3 orders.py --store depot --number A-17`。把 `depot` 换成 `passage`，再运行一次。将两次结果分别与相应门店的 A-17 订单数据比较。

### 如何复现订单查询错误并验证修复结果 {#agent-first-run}

!!! principle "工程原则"
    如果无法复现错误，就很难判断改动是否奏效。**修改代码之前，至少保留一个能复现错误的例子，记下命令、测试数据、预期响应和实际响应。** 修复后再运行同一个例子，就能看出结果发生了什么变化。

请将正确的 `orders.py` 文件保存在相邻的文件夹中，以便后续验证。在训练文件夹中，打开 `orders.py` 文件，并从搜索条件中删除仅 `order_store == store and` 这一条件。剩下的行应该是 `if number_key(order_number) == key:`。

在练习目录中分别执行 `python3 orders.py --store depot --number A-17` 和 `python3 orders.py --store passage --number A-17`。程序漏掉了门店检查，所以两次查询都返回“待自提”。但 Passage 的订单实际上已经发货。用智能体客户端打开这个目录，交给智能体以下任务。

> Passage 门店的订单 A-17 已经发货，查询结果却显示“待自提”。请复现操作员报告的问题并修复查询功能。在 Markdown 日志 `md_protocols/20261210T101500Z-order-status-claude.md` 中记录两家门店在修改前后运行的命令和实际响应。原始订单记录必须保持不变。

这里有两个用于检查编辑前后文本变化的命令。这些命令可以独立执行。

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

修复前，两次请求都匹配到编号为 A-17 的第一条记录。两条命令都输出“待自提”，退出码为 0。把修复后的版本与最初的正确示例对照。门店和订单号必须同时匹配同一条记录。再次运行这两条命令。在 Bash 中，每条命令执行后立即运行 `echo $?`，就能查看它的退出码。

!!! result-check "如何验证结果"
    对比修复 `orders.py` 前后两家门店对 A-17 的查询结果。修复后，`depot` 仍应返回“待自提”，`passage` 应返回“已发货”。两条命令的退出码都应为 0。

## 智能体反复修改代码却没能修好问题，怎么办？ {#agent-debug-hypotheses}

!!! principle "工程原则"
    假设智能体已经改了同一个模块好几次，故障依然存在。**先暂停修改，沿着一条请求检查模块之间传递的数据。例如，表单发出的是哪个门店代码，查询函数收到的又是哪一个？** 找到第一处与预期不符的地方，就知道接下来该验证哪个猜想。

假设服务已经有了网页表单。在命令行查询 Passage 门店的 A-17，结果是“已发货”，操作员的屏幕却仍显示“待自提”。智能体建议再次重写 `find_status`。也许表单发送了另一家门店的代码，也可能表单收到了正确响应，界面却还在显示上一次的结果。再改一次查询逻辑也无法判断究竟是哪种情况。

!!! analogy "生活中的类比"
    想象一下，你点了茶，但实际上他们给你提供了咖啡。收据上写着“茶”，而服务员却把一杯茶放在了柜台旁边。现在，问题就出来了：服务员到底把哪一杯茶从柜台拿走，然后送到哪张桌子上？

> 暂停编辑。在测试表单中选择 Passage，并输入 A-17。对于同一个请求，在智能体的 Markdown 日志中记录三件事，保存在 `md_protocols/` 目录下。记录表单发送时门店代码、API 响应中的状态以及屏幕上的文本。

假设请求中的门店是 `passage`，响应中的状态是“已发货”。如果表单显示“待自提”，就让智能体追踪表单拿到响应后怎样处理它。如果发出的请求里已经是 `depot`，先查表单怎样把选中的门店写进请求。若智能体只能使用终端，你可以在测试用的浏览器中记录请求和响应。在看到这些数据之前，先别认定故障原因。修复后，再按操作员实际使用的步骤走一遍。

!!! result-check "如何验证结果"
    跟踪记录一次对 A-17 的查询，找到第一个出现错误状态的点。如果你只有截图，也要检查服务器响应。这有助于你区分查询错误和显示错误。

在这个练习中，我们想要得到的答案已经明确。在下一章中，我们将讨论其他情况下需要首先确定故障原因或协调程序行为的情形。[如何选择适合的问题解决方法](#agent-methods)
