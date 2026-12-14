# 把手动检查变成自动化测试 {#agent-script-workshop}

!!! principle "工程原则"
    每次修改后都要重新输入命令、核对输出。**把重复步骤提取为一个共用函数，为每个用例单独指定输入和预期结果。**这样添加新场景时就不用复制整套检查。

**准备工作。** 在终端切换到包含可运行的 `orders.py` 的目录。Python 3 自带 `unittest`。只有在[与旧脚本进行比较](#agent-script-inventory)时才需要 `sh`。

把在两家门店手动查询 A-17 的操作改成一组测试，在项目根目录执行一条命令即可运行。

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

!!! analogy "生活中的例子"
    酒店换了门锁，客人的房卡能把门打开。哪怕门锁允许所有人进入，也能通过这项测试。再试试隔壁房间的卡，门应保持锁闭。去没有这笔订单的门店查询，起的就是同样的作用。

如果只按订单号查找，查询 Passage 的 A-17 会得到另一家门店的状态，查询 B-04 会找到另一家门店的订单。下一章将[把这些检查纳入项目的 harness](#agent-harness-growth)。

!!! result-check "如何验证结果"
    使用上面的四个测试。在 `orders.py` 副本的判断条件中删去 `order_store == store and`，保留原测试。两个 `passage` 用例都应失败，两个 `depot` 用例都应通过。恢复条件，确认四个用例全部通过。

## 项目中已有临时脚本时 {#agent-script-inventory}

!!! principle "工程原则"
    把旧脚本迁移到统一的测试套件时，部分检查可能悄悄消失。**为每个旧场景找到对应的新测试，列清两者具体比对哪些内容。**处理输出时的细微变化也可能掩盖回归。

这个练习需要 POSIX shell `sh`。假设客服团队为 Depot 和 Passage 分别写了一个检查脚本。把下面的两个脚本与上面测试集中的前两个测试逐一对照。

把这两个脚本放在 `orders.py` 旁边。第一个脚本 `check-depot.sh` 检查订单号里的小写字母和首尾空格是否会影响查询。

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

两个旧脚本用不同的数据执行同一条命令。在 `test_orders.py` 中，`check_lookup` 负责执行命令。两个测试保留了原有的预期结果，另外两个分别检查存储数据中的空格和所选门店查不到订单的情况。

**检查多余的空格。** 在 `sh` 中，命令替换 `$(...)` 会删除末尾的换行符，同时保留空格。对本例的输出，Python 的 `rstrip("\n")` 有相同的效果。在 `orders.py` 的副本中，把 `print(status)` 替换为 `print("  " + status + "  ")`。Depot 脚本的退出码为 1，测试集中有三个状态检查失败。若使用 `strip()`，就会漏掉这个缺陷。下一步前请恢复正常版本。

!!! result-check "如何验证结果"
    对每个共有场景，在正常版本和有已知缺陷的版本上分别对照新旧检查的结果。查明差异并补回遗漏的检查后，再让 CI 改用统一命令。保留对真实服务的独立集成检查。
