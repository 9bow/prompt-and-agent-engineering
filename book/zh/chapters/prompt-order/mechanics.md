# 顺序为什么会影响回答，如何排查错误 {#3-llm}

从[变体A和D](#2)开始。如果你直接跳到数字部分，[logprob](#20-token-probability-log-probability)表示下一个词元出现的概率的对数。你可以在不运行服务器的情况下阅读这个表格。

在生成第一个提示词之前，模型会接收到符合其工作上下文的整个提示词。在因果变换器中，每个提示词的位置都可以使用之前已访问过的位置。重新排序单词会改变它们的位置以及哪些单词会排在前面。因此，即使单词本身是相同的，下一个提示词的得分也可能发生变化。

在提示词处理（预填充）过程中，因果掩码允许并行计算多个位置的信息。在生成过程中，KV缓存会重用已经计算过的键和值。当生成答案时，可以使用提示词处理过程中的后期规则。单纯的缓存并不能预测模型会倾向于哪个标签。

## 模型看到了什么？ {#5-attention-}

在普通的注意力机制中，每个头部会计算其可使用的位置对应的权重。经过softmax处理后，该行中的权重之和等于1。另一个头部、层或位置则拥有自己的分布。对于每个查询，包括模型生成答案的位置，都会计算出相应的权重。

说“在模型读取规则之前，数据就已经用完了预算”这种说法是错误的。上下文长度确实是一个难以逾越的限制。如果截断操作删除了早期的数据块，那么模型实际上是无法看到这些数据的。在解释结果之前，需要先记录下最终的提示词，并计算其词元数量。 [缩放点产品注意力](https://arxiv.org/abs/1706.03762)

## 排查错误标签 {#6_1}

对于`Famous person: YES`，预期的值为布尔值`false`。应用程序显示“允许”。请检查模板化和截断处理后的实际模型输入，然后再查看应用程序处理前的原始响应。

```{.text .ascii-diagram role="img" aria-label="确认 YES 字段和规则都传到了模型。依次检查原始回答能否解析为 JSON、字段类型和值是否正确，最后检查应用逻辑。"}
模型是否收到了值为 YES 的字段和规则？
  +-- 否 --> 检查模板及截断情况
  v 是
原始回答能解析为 JSON 吗？
  +-- 否 --> 回答无法解析
  v 是
can_be_used 的值
  +--> 字段缺失或类型错误（如 "false"）--> 不符合模式
  +--> true  --> 错误放行
  +--> false --> 标签正确，检查应用逻辑
```

有效的 JSON 可以包含字符串 `"false"` 或布尔值 `false`。请检查 `can_be_used` 的类型。如果标签正确，请追踪应用程序如何解析响应并显示决策结果。如果模型返回了与规则相反的布尔值 `true`，请检查是否会在仅在阻塞特征上有所不同的标记对上再次出现错误。

一个单一的答案无法确定原因。在比较提示词时，需要检查除了提示词之外还有什么因素发生了变化，以及这些变化的顺序如何。

## 哪些因素可能影响结果？ {#4}

<span id="41-recency-bias"></span>**证据的位置。** *Lost in the Middle* 研究了多文档问答和按键查值两种任务。在部分模型上，当相关段落位于长输入的中间时，准确率会下降。实验改变的是回答问题所需证据的位置。它无法确定短文本分类任务中指令的最佳顺序。[Liu 等，Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

<span id="42-instruction-locking"></span>**规则优先级。**“考虑该人是否出名”这一表述存在歧义。“如果该人出名，则始终返回 `false`”这一描述指定了一个预期的标签。后续文本仍然可能影响最终答案。需要测试在仅在该特征上有所不同的两对记录上的合规性。

<span id="43-signal-majority-effect"></span>**邻近字段。**在示例中的 moderation 示例中，`Violence: NO` 和 `Nudity: NO` 表示允许发布，而 `Famous person: YES` 则要求拒绝发布。统计字段并不会决定规则的优先级。可以将可能不相关的字段逐一添加到其他方面相同的记录中，然后比较结果与预期的标签。

### 描述与字段 {#44-vs-framing-effect}

<span id="a-narrative-framing"></span>假设描述写着“照片中有一位名人”。<span id="b-structured-framing"></span>如果描述已经得到证实，可以据此填入 `Famous person: YES`。如果来源只说“可能是一位名人”，提取字段时就要保留这种不确定性。参见[分类模板](#11_1)。

<span id="45-anchor-effect"></span>**请求的开始和结束。**对于简短的分类任务来说，一个方便的起点是每条记录所遵循的规则。而对于涉及长文档的问题，Anthropic建议将文档放在前面，而将任务或问题的描述放在最后。请尝试在自己的数据上应用这两种方法。在比较不同处理顺序时，可以交换同一消息中的各个块，同时保持系统用户角色不变。 [Anthropic’s long-context guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#long-context-prompting)

## 何时需要逐词元诊断 {#7_1}

如果最终的标签无法解释错误，那么比较候选项在第一个出现分歧的点上的得分。

假设应用程序请求的是一个仅包含字段`can_be_used`的对象。在这两种情况下，都需要在完全相同的响应前缀之后比较候选项的得分，例如`{"can_be_used":`。

!!! analogy "生活中的例子"
    两款导航软件沿着同一条街把你带到路口。一个建议转弯，另一个建议直行。要比较它们的选择，就看这个路口。再走几个弯，两者规划路线的起点已经不同了。

### 第 1 步　数据在规则之前 {#_12}

记录准确的输入和输出。如果运行时间返回对数概率，则在有效续作`true`和`false`的不同处找到第一个词元。计算出此模型所使用的结肠和分词器之后的空格。

### 第 2 步　规则在数据之前 {#_13}

仅交换完整的块。使用相同的前缀来响应，并比较相同序列的得分。添加条件性对数概率后，就可以得到某个特定词元序列的对数概率。多个序列可以表示相同的JSON值，例如带有或不带前导空格的情况。

**A和D的分歧点。**在[控制运行](#2)中，两个提示词都包含了解释内容，并且字段为`Famous person: YES`。规则要求的是`false`。为了分别测量词元得分，我们重复使用[相同的Qwen3.5-4B Q6_K模型和 llama.cpp build `8642541`](#prompt-order-reproduction)进行请求。两个回复中的前五个词元组成了`{"can_be_used":`。第六个词元则有所不同。

表格显示了来自`completion_probabilities[5].top_logprobs`的两个候选项。符号 ␠ 表示属于该词元的前置空格。数值保留三位小数。

| 块顺序 | `␠true`的logprob（ID 804） | `␠false`的logprob（ID 867） | 答复 |
| --- | --- | --- | --- |
| A. 数据 → 规则 | −1.470 | −1.953 | `true`，错误 |
| D. 规则 → 数据 | −2.246 | −0.421 | `false`，正确 |

**阅读得分。**这里的logprob是下一个词元概率的自然对数。得分越接近零，该词元出现的可能性就越大。在A中，`␠true`取得了领先。交换之后，`␠false`在D中取得了领先。它的概率从`exp(−1.953) ≈ 14.2%`上升到了`exp(−0.421) ≈ 65.6%`。

这些词元在**过滤之前**就已经被计算出来了。其他词元，包括不同的空白字符变体，也携带一部分概率质量，因此这两个概率之和不必达到100%。采用贪心解码方式时，65.6%的概率并不意味着有66/100的尝试会拒绝该记录。我们会根据该记录的规则来检验是否真的需要拒绝该记录。

**重复测量。** 让服务器持续运行[控制运行](#prompt-order-reproduction)。将这段代码保存为`compare_scores.py`，并与请求文件一起运行`python3 compare_scores.py`。设置`n_probs=10`个请求，每个步骤最多使用10个候选项。在采样器运行之前，设置`post_sampling_probs=False`个请求的得分。 [llama-server响应格式](https://github.com/ggml-org/llama.cpp/blob/8642541b255bfb5dc39cd351a178be09013a55d6/tools/server/README.md#L618-L676)

```python
import json
from pathlib import Path
from urllib.request import Request, urlopen

def run(name):
    body = json.loads(Path(name).read_text(encoding="utf-8"))
    body.update(n_probs=10, post_sampling_probs=False)
    request = Request("http://127.0.0.1:8080/completion",
                      data=json.dumps(body).encode(),
                      headers={"Content-Type": "application/json"})
    with urlopen(request, timeout=120) as response:
        return json.load(response)["completion_probabilities"]

a, d = run("A-YES.json"), run("D-YES.json")
for i, (left, right) in enumerate(zip(a, d)):
    if left["id"] != right["id"]:
        print(i, repr("".join(t["token"] for t in a[:i])))
        for name, step in [("A", left), ("D", right)]:
            print(name, repr(step["token"]))
            for t in step["top_logprobs"]:
                print(t["id"], repr(t["token"]), round(t["logprob"], 3))
        break
else:
    print("No differing token in the positions compared.")
```

脚本会找到第一个不同的词元 ID，输出它的索引、两个响应共有的前缀，以及每个请求选中的词元和候选列表。本次运行的索引为 5，分词方式不同可能会改变这个值。如果列表中缺少某个候选项，可以增大 `n_probs`。排名在前十以外的词元也可能具有非零概率。

### 更换模型 {#12}

仅参数数量并不能决定将规则放置在哪里。训练过程、聊天模板、分词器、输入长度以及解码方法都会影响到结果。对于混合专家模型来说，还需要区分总参数数和每个词元对应的活跃参数数。

在移植提示词时，对相同的标记集合重复进行配对比较。将结果保存为Markdown日志文件，例如`md_protocols/20261210T093000Z-prompt-order-eval.md`。记录确切的模型、修订版本、量化参数、模板以及设置信息。分别对比错误批准和错误拒绝的情况。总结关于实际测试过的模型和条件的结论。
