# 把手动检查变成自动化测试 {#agent-script-workshop}

**准备工作。** 在终端切换到包含可运行的 `orders.py` 的目录。Python 3 自带 `unittest`。只有在[与旧脚本进行比较](#agent-script-inventory)时才需要 `sh`。

你已经在两家门店查过 A-17。下次改完代码后，你或新会话中的智能体还需要同样的命令和预期状态。把它们整理成一项能从项目根目录运行的检查。

## 在一个文件中组织四个用例 {#agent-script-parity}

将下面的 `test_orders.py` 与已能正常运行的 [orders.py](#agent-order-example) 放在同一目录下，在该目录中执行 `python3 -m unittest -v test_orders`。每项测试都运行操作员实际使用的命令。四项测试共用 `check_lookup` 来检查结果，分别传入门店、订单号和预期结果。查不到订单时，`orders.py` 应返回退出码 1。如果程序返回该退出码并输出“未找到订单”，测试就通过了。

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

在正常版本上，四项测试全部通过。带有原始缺陷的版本有两项失败。查询 Passage 的 A-17 时，得到的是另一家门店的状态。查询 B-04 时，找到了所选门店以外的订单。下一章将[把这些检查纳入项目的 harness](#agent-harness-growth)。

!!! analogy "生活中的例子"
    更换酒店锁后，尝试使用两张键卡。客人的钥匙应该能够打开门，而邻近客人的钥匙则应该让门保持锁定状态。如果只使用第一张钥匙卡，就会错过那些能够为所有人打开门的钥匙。在查询测试中，B-04必须存在于Depot中，并在Passage中产生“未找到订单”的结果。

## 项目中已有临时脚本时 {#agent-script-inventory}

这个示例使用了 POSIX `sh` shell。假设支持部门在过去一个月中对Depot和Passage进行了单独的检查。请将上述两个测试与上述两个测试进行比较。

这是来自工作目录的两个脚本。将它们保存在`orders.py`旁边。第一个脚本`check-depot.sh`，用于检查以小写字母输入的数字，并且数字周围有空格。

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "待自提" ]
```

第二个脚本`check-passage.sh`，用于检查另一个门店。

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "已发货" ]
```

运行 `sh check-depot.sh`，然后立即检查 `echo $?`。对 `check-passage.sh` 也执行相同的操作。在工作版本中，这两种检查都是无提示的，并且会以代码 0 退出。如果查询仅比较订单编号，那么 Depot 检查仍然通过，而 Passage 检查则返回 1。

这些旧的脚本使用相同的数据执行相同的命令。在`test_orders.py`和`check_lookup`中，它们处理的是共享的调用方式。两个独立的测试保持了原有的预期结果。另外两个测试则涉及存储数据中的空白字符，以及所选门店的测试失败情况。

**检查是否有额外的空格。**在`sh`中，`$(...)`的替换会去除末尾的换行符，同时保留空格。对于这种输出结果，Python的`rstrip("\n")`也能实现相同的功能。在`orders.py`的副本中，将`print(status)`替换为`print("  " + status + "  ")`。Depot脚本以1退出，而整个测试套件中有三个状态检查失败了。 使用`strip()`可以隐藏这个缺陷。接下来继续处理工作版本。

在替换脚本之前，需要对相同的数据运行旧的脚本和新脚本的测试，包括一个存在已知缺陷的版本。如果旧的脚本能够正常运行某个服务，那么也保留该集成测试。在比较结果后，将CI和其他调用者切换到通用命令。
