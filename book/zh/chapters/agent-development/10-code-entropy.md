# 控制代码库的熵 {#agent-code-entropy}

!!! principle "工程原则"
    一条业务规则要在好几个地方修改。**找出所有做出这项判断的位置，比较各调用方的需求。**同一规则的不同副本在常规输入上结果一致，遇到边界情况却可能分歧。

在修复一个月后，仓库要求提供一个类似于支持部门使用的订单状态界面。你将任务交给一个全新的智能体来处理。该智能体找到了仓库模块，并在那里添加了一个查询功能。对于`A-17`来说，这两个界面看起来都很好用。 但在 Passage 的 `a-17` 处，支持系统显示的是“已发货”，而仓库则显示的是“未找到订单”。这个项目现在有两个查询函数，但只有一个能够处理大小写差异。在发布之前，你会在哪个环节来捕获这些差异呢？

## 为什么一时的便利会增加下次改动的成本 {#agent-entropy-signals}

**代码基数的熵**是一个非正式的名称，用来描述那些累积起来导致变更后果难以预测的不一致性和不必要的依赖关系。这里需要提出两个具体的问题：为了修改一条规则，你需要找到多少种实现方式？如果你漏掉了一条实现方式，那么哪个用户会得到错误的答案呢？

| 在审查过程中你会注意到什么 | 为什么这很重要 | 如何进行调查 |
| --- | --- | --- |
| 仓库和支持对数字的处理方式有所不同 | 客户收到相互矛盾的回答 | 在两个屏幕上输入`passage / a-17`，并对照同源记录检查两个结果。 |
| 门店选择的规则以服务出口的形式重复出现。 | 如果调用者忽略了条件限制，可能会返回其他门店的状态。 | 追踪一个请求，确定返回记录的门店实际位于何处。 |
| 共享函数已累积`for_support`和`for_receipt`开关 | 甚至更改收据标签也需要了解多种模式组合。 | 比较每个来电者所需的内容。打印和查询可能因不同的原因而发生变化。 |
| 出现了三个相似的脚本。 | 它们的名称并不能说明它们只是验证退出代码0还是实际的状态。 | 在两家已知答案不同的门店尝试相同的号码。 |

在下面的[示例](#agent-entropy-refactor)中，支持忽略大小写，但仓库并不如此。观察`passage / a-17`的结果会有何不同。经过修复后，两者都使用相同的比较键。仓库仍然会在标签上打印原始的数字。

```{.text .ascii-diagram role="img" aria-label="修改前只有客服能查到 a-17。修改后客服和仓库都用 number_key 比较，标签仍保留原始编号。"}
修改前：保存的是 A-17，输入的是 a-17
  客服      -> a-17 = a-17
  仓库      -> A-17 != a-17

修改后：
  客服    ----+
              +-> number_key
  仓库      --+   a-17 = a-17
    |
    +-> 标签： A-17
```

!!! result-check "如何验证结果"
    让同一个边界输入走两条路径。对每一处差异，找出能解释它的需求，否则记为潜在缺陷。

## 何时推进下一个功能增量，何时暂停 {#agent-entropy-routine}

!!! principle "工程原则"
    新功能可以运行，但有逻辑重复，或测试漏掉了已知故障。**先暂停增加功能，复现问题，再请独立评审者检查受影响的模块边界。**后续功能可能依赖这个绕过架构的做法，让修复成本更高。

**何时继续开发？** 新的[功能增量](#agent-spec-to-change)已通过端到端检查，原有场景仍能通过，规则的实现也仍在约定的模块中。例如，现在两张 A-17 卡片都只显示各自门店的事件。这时就可以开始做[事件排序](#agent-feature-milestones)了。

**何时暂停添加功能？** 如果界面绕过服务直接查询订单、新模块重复实现了部分规则，或者明知存在缺陷而测试仍然通过，就应暂停。记录当前版本，给智能体分配[不同的问题，分别进行独立审查](#agent-review-example)。

| 检查要点 | 如何获取证据 |
| --- | --- |
| 建筑 | 根据[项目规则](#agent-repo-instructions)来追踪请求的过程。确定订单被选中的位置以及显示结果的人是谁。 |
| 复制 | 通过订单字段和样本输入进行查询。比较`passage / " a-17 "`的支撑和仓库结果。名称不同的函数可能只共享部分逻辑。 |
| 测试 | [重新引入一个已知的缺陷](#agent-independent-verification)在副本中。如果测试从相同的查询函数中得到预期的结果，那么比较的两方都可能出错。使用订单记录作为参考，以验证测试是否能够发现该缺陷。 |

在确认违规行为已修复后，执行**功能工作**。在新的版本中，重复该失败场景，检查其他门店，并运行共享套件。[记录审查结果](#agent-review-decision)。

```{.text .ascii-diagram role="img" aria-label="确认新行为、回归测试、缺陷检测和模块边界都符合要求后再继续。有疑问时暂停开发，核实并修复问题后重新检查。"}
  +--> 新场景的端到端流程是否跑通？
  |    原有场景是否仍能通过？
  |    测试能否查出故障副本中的缺陷？
  |    规则是否仍在约定的模块中？
  |          |
  |          +-- 全部通过 --> 下一轮功能开发
  |          |
  |          v 否 or uncertain
  |    暂停新功能开发
  |    记录代码版本并审查变更
  |    核实审查结果并修复已确认的缺陷
  |          |
  +----------+ 重复检查
```

**定期扩大审查范围。** 例如，完成三次与订单有关的改动后，看看哪些文件总是一起改，哪些错误需要在两处修复，哪些临时客服脚本现在每个班次都在运行。比较指标时，选择可比的版本和同一组模块。统计自行实现的代码时，排除自动生成的代码和第三方代码。相似的代码行只能帮你找到值得检查的片段。要判断它们是否承担相同的职责，还得看调用方和实际行为。[哪些脚本应纳入 harness](#agent-harness-reuse) · [如何排查疑似死代码](#agent-dead-code)

如果由另一个智能体来审查这一更改，请让其保存一个Markdown报告，例如`md_reviews/20261211T120000Z-order-lookup-entropy.md`。经过重复审查后的结果可能是：“在修复之前，支持和仓库都拥有各自的比较规则。对于`passage / " a-17 "`，只有支持系统显示了相关状态。” 在修复之后，两个屏幕都使用相同的规则，并返回‘已发货。不过，收据上仍然显示着原来的数字。一个月后，审查者会有一个输入和预期的结果，以便验证这一结论是否正确。

!!! result-check "如何验证结果"
    在最终版本上运行新场景和原有检查，指出共用规则由哪个模块负责。在单独的副本里重新引入已知缺陷，确认测试确实因该缺陷而失败。

## 在保持行为不变的前提下简化代码 {#agent-entropy-refactor}

!!! principle "工程原则"
    两个函数可能使用相同的计算方式，却需要不同的输出格式。**只提取真正共用的规则，保留各调用方的要求。**这样修改一处逻辑时，也能保持其他客户端需要的数据格式。

**在开始之前。**请复制正在使用的[orders.py](#agent-order-example)和[five tests](#agent-regression-suite)。你需要使用Python 3以及`patch`工具。在包含这些文件的目录下进行操作。首先执行`case.patch`，然后执行`warehouse.patch`，这样你可以在每次更改后比较结果。

哪些操作应该一起进行更改？支持系统和仓库可以使用相同的比较键，即`number_key(text)`。标签需要存储到登记处的数字，包括其原始的空格和大小写。对于`b-04`的查询应该打印出`' B-04 '`。在测试中直接编写预期的字符串。使用相同的函数进行计算可能会在比较的双方都产生相同的错误。 [Sandi Metz关于过早抽象](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)

!!! analogy "生活中的例子"
    图书馆目录可以把“McDonald”和“mcdonald”当成相同的检索词。书展的名牌却要保留封面上的大小写。如果只保存检索用的键，原来的写法就可能丢失。

在 `orders.py` 旁边保存 `warehouse.py`。仓库在打印标签时需要原始编号和状态信息，因此只需要状态信息即可。

```python
from orders import ORDERS


def warehouse_label(store, number):
    for order_store, raw_number, status in ORDERS:
        if order_store == store and raw_number.strip() == number.strip():
            return f"{raw_number}: {status}"
    return None
```

执行 `python3 -c "from warehouse import warehouse_label; print(repr(warehouse_label('passage', ' a-17 ')))"`。仓库返回 `None`，而支持系统则找到符合相同条件的订单。仓库引入了第二个比较规则，但两者之间存在细微差别。

**首先修复行为。**将这一更改保存为`case.patch`，并用`patch -p0 < case.patch`进行应用。现在，比较的双方都能一致地处理空白和大小写问题。

```diff
--- warehouse.py
+++ warehouse.py
@@ -4,5 +4,5 @@
 def warehouse_label(store, number):
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip() == number.strip():
+        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
             return f"{raw_number}: {status}"
     return None
```

再调用一次。预期结果为 `'A-17: 已发货'`。也要运行本例末尾的两次 `b-04` 查询，并记录结果。

**现在让两个模块共用订单号比较规则。** 把第二处改动保存为 `warehouse.patch`，在应用第一处改动后执行 `patch -p0 < warehouse.patch`。比较时使用已有的 `number_key`，输出时仍然显示记录中的原始订单号。

```diff
--- warehouse.py
+++ warehouse.py
@@ -1 +1 @@
-from orders import ORDERS
+from orders import ORDERS, number_key
@@ -4,5 +4,6 @@
 def warehouse_label(store, number):
+    key = number_key(number)
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
+        if order_store == store and number_key(raw_number) == key:
             return f"{raw_number}: {status}"
     return None
```

请比较第二次修改前后的结果。Passage和`' a-17 '`仍然会得出`'A-17: 已发货'`的结果。使用`repr`来验证`warehouse_label('depot', 'b-04')`会得出`' B-04 : 打包中'`的结果，而原始空格的情况则会产生`warehouse_label('passage', 'b-04')`的`None`结果。重构应该保留这三种结果。 只有查询规则是共享的。两个模块仍然会扫描订单。如果记录选择也在一个地方进行，那么提取一个共享的查询，让每个调用者自行格式化状态或标签。

1. 在你的Markdown会话日志中记录`md_protocols/`，记录每个调用者在相同数据上的原始行为。尝试使用一个普通的数字，加上周围的空格，以及来自另一个门店的订单。分别记录收据上显示的内容。
2. 如果现有的行为是错误的，那么请记录下这个缺陷并进行修复。之后，将修改后的规则移动到另一个共享的位置，然后重新执行检查。这样就能区分出是出于故意的行为改变，还是因为移动代码而产生的意外后果。 [重构的定义](https://martinfowler.com/bliki/DefinitionOfRefactoring.html)
3. 重复每个调用者的原始场景。将示例、结果和决策记录在你的[Markdown会话日志](#agent-work-journal)中的`md_protocols/`部分。如果共享代码需要许多特定于客户的例外情况，那么需要重新考虑这些客户是否真的具有相同的责任。

!!! result-check "如何验证结果"
    重构前记录每个调用方的输出，重构后重复相同的请求。既要核对选中的数据，也要核对它原来的显示形式。

## 删除前如何确认代码已无用 {#agent-dead-code}

!!! principle "工程原则"
    按名称搜索时找不到函数的调用点。**删除前先检查按名称注册、自动发现机制和外部调用方。**框架、定时任务或其他项目都可能调用这个函数。

*死代码*通常意味着一个无法到达的分支，或者是一个没有副作用的计算，其结果无人使用。在文本搜索中找不到直接调用的情况，是进行排查的起点。例如，[测试文件](#agent-script-parity)中没有一行调用了`test_same_number_in_passage()`。然而，`unittest`能够发现一些以`test`为前缀的方法。 [单位测试加载方法](https://docs.python.org/3/library/unittest.html#unittest.TestLoader.testMethodPrefix)

!!! analogy "生活中的例子"
    家里没人记得上次什么时候用过玄关里的那把钥匙。问过才知道，检修员每年要用它打开一次电表箱。扔掉钥匙前，还要问问那些只按期上门的人。

复制这两个文件，在副本上实验。运行 `python3 -m unittest -v test_orders`。[验收后的测试套件](#agent-regression-suite)中五项测试应该全部通过。只把 `test_spaces_in_passage_input` 改名为 `example_spaces_in_passage_input`，再运行同一条命令。剩下的四项测试都能通过。在输出中查找 `test_same_number_in_passage`，可以看到不带空格的 A-17 仍有测试覆盖，但 Passage 门店中首尾带空格的输入已经没人检查了。恢复 `test_` 前缀，确认五项测试都执行了。

对于应用程序代码，需要检查处理程序的注册情况、插件、公共导入文件、定时任务，以及你仍然支持的旧格式。寻找能够区分删除前后行为的输入参数。如果存在外部客户端，请记录知道其合同信息的人。一旦确定了代码的用途以及其冗余性的原因后，就对代码进行少量修改，然后通过常规入口点重新运行检查程序。

!!! result-check "如何验证结果"
    在独立副本中比较删除前后实际运行的测试列表和各调用方的行为。如果仍可能存在外部调用，先弄清相应的接口约定。


[如何独立审查变更](#agent-cross-review)
