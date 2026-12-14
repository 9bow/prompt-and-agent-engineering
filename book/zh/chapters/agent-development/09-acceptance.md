# 从用户视角验证变更 {#agent-acceptance}

!!! principle "工程原则"
    测试全部通过，用户就能完成任务吗？**使用与用户相同的权限，按实际操作路径验证一个预先知道结果的场景。**只调用内部函数可能漏掉输入处理、数据选择或结果显示中的错误。

**在开始之前。**将 `orders.py` 和 [test_orders.py](#agent-script-parity) 复制到单独的文件夹中。从 `python3 -m unittest -v test_orders` 开始执行。所有四个测试都应该通过。在差异文件中，将标记为 `-` 的行替换为标记为 `+` 的行。最后，保留完整的实现代码，并保留所有五个测试。

你的智能体报告称，有四项自动化测试通过了。支持部门希望了解这些修复能否在发布时投入使用。请回到工单界面。客户提供了编号A-17，操作员选择了Passage。你即将发布的版本中，操作员会看到什么状态呢？

## 操作员看到的结果 {#agent-order-criteria}

使用已修正的[订单服务](#agent-order-example)。操作员已经选择了可以访问的门店。在运行检查之前，先记录下从订单记录中预期的答案。现在在包含`orders.py`的目录中运行命令，并将每个结果与表格进行比较。

| 命令 | 显示给操作员的消息 | 退出代码 |
| --- | --- | ---: |
| `python3 orders.py --store depot --number ' a-17 '` | 待自提 | 0 |
| `python3 orders.py --store passage --number A-17` | 已发货 | 0 |
| `python3 orders.py --store depot --number b-04` | 打包中 | 0 |
| `python3 orders.py --store passage --number B-04` | 未找到订单 | 1 |

一起阅读最后两行内容。第一行确认了B-04确实存在于Depot中，而且存储中的数字并没有妨碍匹配操作。“未找到订单”在Passage处的测试实际上是在检测各个门店之间的边界。如果数据中完全没有B-04这个数据，那么同样的测试结果将无法提供关于该边界的任何有价值的信息。

!!! result-check "如何验证结果"
    分别运行一个正常场景和一个应当查无结果的场景。对照需求核实用户看到的响应以及成功或失败的信号。

## 验收依据 {#agent-acceptance-evidence}

!!! principle "工程原则"
    读取操作可能返回正确答案，同时改动了数据。**调用前独立保存一份状态快照，调用后与实际状态逐项比较。**只看返回值和记录数可能漏掉单个字段的变化。

保存一个Markdown验收日志，例如`md_protocols/20261210T111000Z-order-status-acceptance.md`。对于每个命令，记录程序修订版本、输入、预期输出和实际输出以及退出代码。你还可以将这四种场景以[自动化运行](#agent-script-parity)的形式呈现出来。 该[规范](#agent-spec-example)还做出了另一项承诺：查看状态时，订单数据仍然会被保留。程序可以在修改不同记录的同时打印出正确的答案。此外，我们原型中的每个CLI调用都从一个新的列表开始。

请将这段代码保存为 `check_readonly.py`，并将其与 `orders.py` 放在一起，然后运行 `python3 check_readonly.py`。此时，查询和数据比较都在同一个进程中完成。在调用之前拍摄的快照可以让你即使在答案为正确的情况下也能发现变化。

```python
from copy import deepcopy
from orders import ORDERS, find_status

before = deepcopy(ORDERS)
for store, number, expected in [
    ("passage", "A-17", "已发货"),
    ("passage", "B-04", None),
]:
    actual = find_status(ORDERS, store, number)
    if actual != expected:
        raise AssertionError((store, number, expected, actual))
    if ORDERS != before:
        raise AssertionError("Order records changed during lookup")
print("Order records were preserved after both a hit and a miss")
```

重复执行 `python3 -O check_readonly.py`。在优化过程中，[Python会移除 `assert` 条语句](https://docs.python.org/3/using/cmdline.html#cmdoption-O)，包括其中的调用语句。在这里，查询是在单独的一行中进行的，而 `if` 个条件检查了结果以及以任意模式存储的记录。

你已经通过CLI查询了四个请求，并确认了两个函数调用保留了记录。如果发布过程中包含网页表单，请使用操作员账户在测试环境中打开该表单。选择Passage，输入A-17，查看发送来的门店代码，并阅读**屏幕上的**状态信息。本地原型涵盖了查询和命令行功能。表单和用户权限则需要单独的场景来处理。

!!! result-check "如何验证结果"
    在测试副本中，保存快照后、比对前只改一个字段，保持记录数不变。确认检查能报告这处差异。

## 验证验收检查本身 {#agent-independent-verification}

!!! principle "工程原则"
    测试与程序可能犯同一个错误。**根据需求和原始数据独立推导预期结果，避免调用被测逻辑。**这样实现中的错误就不会连带改变标准答案。

Passage的操作员从收据上复制了一个订单编号。查询字段中包含`' a-17 '`（引号标出了边界）。该订单确实存在。[查询规范](#agent-spec-example)要求在两家门店都使用相同的比较规则。我们的检查能否发现这种特定组合中的错误呢？

在单独的目录中放入可运行的 [orders.py](#agent-order-example)、[含四项测试的 test_orders.py](#agent-script-parity) 和 [check_readonly.py](#agent-acceptance-evidence)。在 **`find_status` 函数内部**找到 `key = number_key(number)`。本次实验只替换这一行。

```diff
-    key = number_key(number)
+    key = number_key(number) if store == "depot" else number.casefold()
```

在Passage中，修改后的查询现在可以保留操作数输入的任意空格。在运行每个命令之前，先预测其结果。

| 命令 | 工作版本 | 包含修改后代码的版本 |
| --- | --- | --- |
| `python3 -m unittest -v test_orders` | 四个测试通过 | 同样的四个测试通过 |
| `python3 check_readonly.py` | 记录被保存下来 | 记录被保存下来 |
| `python3 orders.py --store passage --number ' a-17 '` | “已发货,” 退出 0 | “未找到订单,” 退出 1 |

现有的测试在 Depot 中只使用带有空格的数字。而在 Passage 中，它们使用没有空格的数字。只读检查用于判断记录是否发生了变化。将两种版本、输入和结果都记录到 `md_protocols/` 中的 Markdown 验收日志中。

**第五次测试应该得到什么预期结果呢？** 假设测试从同一个有问题的 `find_status` 中得出预期的退出代码。函数返回了 `None`，所以测试期望的退出代码是 1。需要比较两个关于 `passage / " a-17 "` 的检查。

```{.text .ascii-diagram role="img" aria-label="带空格的查询失败。用同一个函数计算预期结果，测试仍会通过。根据规格和原始记录应返回已发货和退出码 0，因此独立测试能发现缺陷。"}
passage / " a-17 "  -->  未找到订单，退出码 1
  |
  +--> 用同一个 find_status 得到预期结果
  |    未找到订单，退出码 1     --> 测试未发现缺陷
  |
  +--> 根据规格说明和 A-17 的记录确定预期结果
       已发货，退出码 0         --> 测试发现缺陷
```

规范要求忽略周围的空格。A-17 的 Passage 记录中写着“已发货”。需要检查文本和退出代码 0。

### 针对 Passage 的第五个测试 {#agent-regression-suite}

在[原始 four-test 文件](#agent-script-parity)中的 `OrderLookupTests` 类的末尾添加此方法。在 `orders.py` 中保留修改后的代码，用于首次运行。

```python
    def test_spaces_in_passage_input(self):
        self.check_lookup("passage", " a-17 ", "已发货", 0)
```

运行 `python3 -m unittest -v test_orders`。只有新的测试失败了：查询命令的返回代码为 1，而不是 0。恢复 `key = number_key(number)` 并再次运行整个测试套件。现在所有五个测试都通过了。将更新后的 `test_orders.py` 从实验中复制回你的项目中，同时将有效的 `orders.py` 也复制回来，并在那里重新运行测试。使用这个测试套件来检查后续所做的更改。

!!! result-check "如何验证结果"
    确认测试因违反目标规则而失败，修复后通过。环境准备失败无法证明测试能捕获这个缺陷。

### 谁来检查验证程序？ {#agent-verifier-audit}

!!! principle "工程原则"
    过于严格的测试可能拒绝正确的实现。**验证约定的行为，允许采用不同的合规实现。**这样更换内部算法时就可以沿用原有验收标准。

向实施者提供规格说明和常规测试。在验收之前，选择额外的输入，并根据源记录计算出预期的答案。可以将这项工作委托给另一个智能体来处理。将计算结果与操作员的约定进行比对。

使用干净的工作副本来测试**你打算发布的版本**。验证器提供输入，并读取输出和退出代码。保留参考信息，并将其报告在它的控制之下。正在测试的程序可以写入自己的工作目录。

如果智能体提出了不同的预期答案，需要与需求负责人确认规则是否发生了变化。

| 检查可能会失败的情况 | 如何在发布之前发现这些问题 |
| --- | --- |
| 它接受一个存在已知缺陷的程序。 | 从实验中运行两个版本的程序。控制查询应该能够区分它们。 |
| 它会拒绝一个正确的程序。 | 假设查询通过预先指定的门店和编号来构建索引。如果规格要求正确，那么无论是索引查询还是行扫描都应该能够通过。需要特定的内部调用次数作为额外的判断依据。 |

一个有效的额外案例来自与用户的协议。如果规格说明对内部连字符不作任何说明，则带有新连字符规则的隐藏测试会在事实发生后强制要求。缺少一个案例，也没有告诉你开发商的意图。*奖励黑客*意味着利用评价机制获得高分，而基本目标仍未实现。公开结果和搁置结果之间的差距是进行调查的理由。

!!! analogy "生活中的例子"
    在修理行李箱之后，有人试图通过把手来提起空行李箱，然后将其滚到轮子上。两次检查都通过了，但是当提起装有物品的行李箱时，把手还是掉了下来。顾客理所当然地期望能够带着里面的物品一起抬起行李箱。这种情况应该被记录在检查记录中。螺丝的颜色并不会影响把手的坚固性。

将版本号和实际结果追加到 `md_protocols/` 目录下的验收日志中，并给客服团队一份简短的摘要。需要开启新会话时，这份摘要也能派上用场。[上下文中应保留什么](#agent-context) · [如何记录已验证的结果](#agent-work-journal)

!!! result-check "如何验证结果"
    设想另一种行为相同的实现。如果测试拒绝它，就找出违反的具体需求，或去掉测试中多余的限制。
