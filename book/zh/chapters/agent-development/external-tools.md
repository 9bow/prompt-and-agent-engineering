# 智能体使用外部服务时 {#agent-external-tools}

!!! principle "工程原则"
    智能体可能传入一个格式正确、却属于他人的资源标识符。**服务端要核实已认证用户是否有权对该资源执行指定操作。**参数格式正确并不能证明用户拥有访问权限。

使用`orders.py`，你可以运行本地命令来检查其中任一商店。现在假设支持要求你将智能体连接到一个订单服务中，每个操作员只能访问指定商店。在给智能体一个查询工具之前，确定代表特定操作员发出的呼叫可以返回谁的命令。然后使用相同的虚构命令来比较两种方法来查取它们。[操作员可以进入哪家店？](#agent-tool-identity) · [哪个检查工具适合任务？](#agent-tool-evals)

## 服务如何判断可以查询谁的订单 {#agent-tool-identity}

扩展这个例子。一个智能体登录后，应用程序会从访问服务处获取其允许的门店列表。Passage 的某位智能体请求 A-17。智能体提议使用 `find_order(store="passage", number="A-17")`。如果参数被设置为 `depot`，那么谁的权限将主导这个请求呢？

```text
操作员 → 应用确认身份和可访问的门店
模型   → 提出工具名和参数
           工具处理程序检查门店和请求的操作
           ├─ 允许 → 以只读权限调用订单服务
           └─ 拒绝 → 不透露其他门店的订单信息
```

!!! analogy "生活中的例子"
    在自提点，工作人员根据运单号找到包裹，交付前再核对领取人和订单上的收件人信息。运单号回答的是“哪个包裹”，要知道“谁能领取”还得单独核实。

一种设计方式是在工作环境和服务之间设置一个可信的代理。它会从经过认证的会话中获取用户的身份信息，在运行智能体建议的脚本之外的过程中存储或获取服务凭证，并允许与所需服务的连接。接收服务的智能体会验证词元的受众身份以及允许的操作。 在MCP中，使用OAuth时，词元会与接收服务器绑定。下游API调用需要与该API相关的有效凭证。日志只需要操作ID和访问决策即可。 [MCP授权](https://modelcontextprotocol.io/specification/latest/basic/authorization)

**使用测试数据进行验收检查。** 对于只能访问 Passage的操作员来说，尝试进行三次请求。`passage / A-17` 应该返回 “已发货”。`depot / A-17` 应该在返回该订单的任何详细信息之前被拒绝。尝试使用只读权限更改状态也应该被拒绝，保持记录不变。这些检查涵盖了账户集成。 在我们的本地 `orders.py` 中，操作员可以访问两个门店。

!!! result-check "如何验证结果"
    用同一测试账号分别请求有权和无权访问的对象。确认拒绝响应没有泄露他人的数据。

## 比较两种订单查询工具 {#agent-tool-evals}

!!! principle "工程原则"
    两个工具能给出相同答案，所需步骤却不同。**在相同任务、数据和权限下比较它们。**这样可以看出每个接口为得到正确答案需要多少次调用、返回多少额外数据。

**在开始之前。** 使用 Python 3 和 [orders.py](#agent-order-example)，结合三个原始的订单数据。输出中的每对数据都包含了一个结果以及一个调用次数。所有页面都是本地构建的。

确定了可以读取哪些行之后，需要考虑智能体使用这些行的便利性。操作员需要一个数字的状态。你可以选择`list_orders`，这样每次从选定的门店读取一行数据，并返回指向下一页的指针。或者选择`find_order`，这种方式同样需要一个订单编号。这两种方式都是只读的，并且仅限于允许使用的门店。哪种接口更适合这项任务呢？

在工作中的`orders.py`旁边保存`compare_tools.py`。它模拟了智能体在本地对工具的响应。当页面大小为1时，即使有三条记录，分页功能仍然可见。该脚本展示了如果智能体不断查询页面直到找到匹配项或到达最后一页时，它会收到什么结果。

```python
from orders import ORDERS, find_status, number_key


def list_orders(store, offset, page_size=1):
    if page_size < 1:
        raise ValueError("page_size must be positive")
    rows = [(number, status) for shop, number, status in ORDERS if shop == store]
    end = offset + page_size
    page = rows[offset:end]
    next_page = end if end < len(rows) else None
    return page, next_page


def find_order(store, number):
    return find_status(ORDERS, store, number)


def scan(store, number):
    offset = 0
    calls = 0
    while offset is not None:
        page, offset = list_orders(store, offset)
        calls += 1
        for raw_number, status in page:
            if number_key(raw_number) == number_key(number):
                return status, calls
    return None, calls


for shop, number in [("depot", "b-04"), ("passage", "B-04"), ("passage", " a-17 ")]:
    status, calls = scan(shop, number)
    direct = find_order(shop, number)
    print(shop, repr(number), (status, calls), (direct, 1))
```

运行`python3 compare_tools.py`。第一个元组显示了基于列表的回答和调用次数。第二个元组则显示了直接查询时的相同指标。

| 查询 | 预期答案 | `list_orders`电话 | `find_order`电话 |
| --- | --- | ---: | ---: |
| `depot / b-04` | 打包中 | 2 | 1 |
| `passage / B-04` | 订单缺失(`None`) | 1 | 1 |
| `passage / ' a-17 '` | 已发货 | 1 | 1 |

**测量结果说明了什么？** 两种工具都给出了三个正确答案。第一个场景查的是另一笔订单，列表里却也出现了 A-17。要确认订单不存在，必须一直读到最后一页。在副本中改变每页大小和记录数，调用次数与无关数据量可能朝不同方向变化。第二次运行时，在 `list_orders` 的定义中设置 `page_size=2`。切片的结束位置和下一页的起点都使用 `end`。现在查询 `depot / b-04` 只需调用一次列表工具，之前需要两次。

**哪些情况真正需要智能体？**脚本会统计工具调用的次数。运行单独的实验来比较不同智能体的表现。

1. 修复模型、上下文设置、权限、预期结果以及预算问题。给一组只提供工具列表，给另一组只提供直接查询功能。
2. 使用相同的请求，包括缺少订单编号的请求，以及需要明确说明的没有门店的请求。
3. 在`md_protocols/20261211T130000Z-order-tools-eval.md`中，记录模型使用报告中的正确结果、调用次数、重试次数、实际输入和输出词元，以及达到可接受答案所需的时间。

对新鲜请求进行测试描述。如果每条请求都在授予的权限范围内得到正确的答案，那么这两种方式都是可行的。 [工具评价实例](https://www.anthropic.com/research/writing-tools-for-agents)

!!! result-check "如何验证结果"
    分别测试查到和查不到的情况。比较正确率、响应数据量和重试次数，再测算智能体从开始到通过验收的成本。
