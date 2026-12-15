# 如何为命令行程序编写自动化检查 {#agent-script-workshop}

!!! principle "工程原则"
    在订单查询练习中，每次修改后都要对两家门店分别运行 `orders.py`，再拿输出的状态和订单记录进行核对。**把反复执行的步骤提取成一个共用函数。每个用例分别指定门店、订单号、预期消息和退出码。** 这样，增加用例时就不必复制整段测试代码。

**练习准备。** 打开终端，进入修正后的 `orders.py` 所在的目录。Python 3 自带 `unittest` 模块。只有在[与旧脚本对比](#agent-script-inventory)时才需要 `sh`。

我们将把 A-17 的手动验证流程转化为可以在两个独立的门店进行的一系列测试。整个流程可以由一个团队来管理，从项目的初始阶段就开始了。

## 在一个文件中编写四项订单查询测试 {#agent-script-parity}

将下面的代码保存为 `test_orders.py`，与能正常运行的 [orders.py](#agent-order-example) 放在同一目录下。进入该目录，运行 `python3 -m unittest -v test_orders`。每个测试都会执行操作员实际使用的命令。四个测试都调用 `check_lookup`，分别传入门店代码、订单号、预期消息和预期退出码。例如，查不到订单时，预期 `orders.py` 的退出码为 1。如果程序确实返回 1 并输出“未找到订单”，测试就通过了。

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "待自提", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "已发货", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "打包中", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "未找到订单", 1)
```

!!! analogy "生活中的类比"
    假设酒店里的锁已经被更换了。钥匙可以打开门。即使使用允许所有人进入的锁，这个测试仍然有效。另外，还需要一把来自隔壁房间的钥匙。门应该仍然保持关闭状态。在商店里找到一种不存在的订单，也会起到同样的作用。

如果仅通过比较订单号来查找，对 Passage 的两次测试将以不同的方式暴露出相同的错误。请查看 `check_lookup` 中两个断言的顺序。

- 对于 Passage 的 A-17，无论是否检查了门店，两种版本都能找到订单。退出代码 0 满足了第一个断言。第二个断言能够捕捉到错误，因为程序打印出的是“待自提”，而不是“已发货”。
- 对于 B-04，预期的结果是“未找到订单”，代码为 1。如果搜索返回来自 Depot 的具有代码 0 的国外订单，测试将在仅进行一次比较后停止。很快，就会进行文本本身的比较。

**与智能体开启一个新的对话框，且不保留任何测试开发的历史记录。** 需要使用 Python 3，同时还需要一个包含本章节中正确的 `orders.py` 和 `test_orders.py` 文件的文件夹。请智能体在 Passage 中找到测试 A-17，并在不使用任何新脚本的情况下重现它。在这个项目中，目录名称作为测试的标识符。依次执行这些命令。

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

第一个命令列出了四个测试名称，但没有运行它们。第二个命令运行了一个测试，第三个命令运行了所有四个测试。在 `orders.py` 的副本中，删除 `order_store == store and ` 中的条件语句。重复最后两个命令。单个测试失败，因为程序返回的是“待自提”，而不是“已发货”。在整个测试套件中，有两个测试失败，因为查找条件也从错误的门店返回了 B-04。恢复正常工作版本。

在下一章中，我们将讨论如何为某个项目开发 harness。 [如何为项目开发 harness](#agent-harness-growth)

!!! result-check "如何验证结果"
    使用正确版本的程序运行 `test_orders.py` 中的四个测试，以验证订单的检索功能。在 `orders.py` 的副本中，删除条件 `order_store == store and`，保持其他测试不变。对于 `passage` 的两个测试应该失败，而对于 `depot` 的两个测试则应该通过。重新添加该条件，确保所有四个测试都通过。

## 如何把一次性脚本中的检查纳入测试套件 {#agent-script-inventory}

!!! principle "工程原则"
    当你用共享的测试套件替换单独的测试脚本时，很容易丢失一些断言。**将每个旧场景与新的测试匹配，并检查它们是否验证相同的属性，包括状态消息中的空白字符以及命令的退出代码。**即使测试处理输出的方式发生了微小的变化，也可能隐藏出故障现象。

此比较需要使用 POSIX `sh` shell。假设支持团队在过去一个月中已经为 Depot 和 Passage 分别构建了相应的检查程序。请将上述两个测试结果与前面的两个测试比较。

以下是来自工作目录的两条脚本。请将它们保存在 `orders.py` 旁边。第一条脚本 `check-depot.sh` 用于检查输入的数字是否包含空格和小写字母。

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "待自提" ]
```

第二个脚本 `check-passage.sh` 用于检查执行 A-17 命令时，是否在 Passage 中打印出“已发货”字样。

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "已发货" ]
```

运行 `sh check-depot.sh`。紧接着，运行 `echo $?`。对 `check-passage.sh` 也重复此过程。在正常工作版本中，这两种检查都会返回 0，表示一切正常。而在仅比较订单号的版本中，Depot 的脚本仍然返回 0，而 Passage 的脚本则返回 1。

这两种脚本都运行 `orders.py` 文件，每个商店对应一个脚本。在 `test_orders.py` 中，`check_lookup` 辅助函数会执行相应的命令。`test_depot` 和 `test_same_number_in_passage` 方法会像脚本一样检查 A-17 的相同两种状态。其余的测试则验证尽管存储的数字中有空格，但 Depot 中仍然能找到 B-04，并且 Passage 中不存在 B-04。

**如何发现多余的空格。** 在 `sh` 中，命令替换语法 `$(...)` 会去掉末尾的换行符，但保留空格。在 Python 中可以用 `rstrip("\n")` 复现这一行为。在 `orders.py` 的副本中，把 `print(status)` 改成 `print("  " + status + "  ")`。Depot 的脚本会返回 1，三项状态检查都会失败。如果使用 `strip()`，这些检查就发现不了这个缺陷。继续下一步之前，请切回修复后的版本。

!!! result-check "如何验证结果"
    在两个版本的 `orders.py` 上分别运行旧脚本和新测试。查询 Passage 的 A-17 时，两套检查都应在正确版本上通过，在漏掉门店比较的版本上报错。在 CI 中替换脚本前，先弄清结果为什么不一致，补回遗漏的检查。与真实服务交互的集成测试要单独保留。
