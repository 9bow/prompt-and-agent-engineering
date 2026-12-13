# 5. 控制重复 {#5}

在指定的时间窗口内，使用词元历史记录进行三次惩罚。这些惩罚甚至会影响贪心的解码过程，因为它们会在最大排名被选定之前改变排名。

## 5.1 重复惩罚 {#51-repeat-penalty}

**在开始之前。**下面的代码片段展示了计算的一部分。要在 Python 3 中运行它，请在代码前加上 `token, recent_tokens, logit, penalty = 7, [7, 9], -3, 1.2`，在代码后加上 `print(logit)`。然后，将列表中的 7 替换为 8，看看惩罚是否仍然适用。

| 参数 | 类型 | 默认中性值 |
| --- | --- | --- |
| `repeat_penalty` | float | 1.0 |

对于历史窗口中的某个词元，将正logit除以惩罚值，将负logit乘以该结果。大于1的因子会使两种情况下的得分都降低。

```python
if token in recent_tokens:
    logit = logit / penalty if logit > 0 else logit * penalty
```

例如，当因子为1.2时，logit为3的词元对应的得分变为2.5，而logit为−3的词元对应的得分变为−3.6。如果另一个候选项的logit为2.8，那么即使top_k为1，惩罚值也可能改变获胜者。 [刑罚的执行](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp)

| repeat_penalty (p) | 作用 |
| --- | --- |
| 1.0 | 关闭 |
| 1.0 &lt; p ≤ 1.1 | 轻微抑制重复 |
| 1.1 &lt; p ≤ 1.3 | 常用调节范围 |
| p &gt; 1.3 | 强烈抑制重复，可能影响输出质量 |

> 为了获得结构化的输出，从`repeat_penalty = 1.0`开始。这种惩罚适用于词元ID。在JSON中，一个单独的冒号与一个引号组合在一起可能会产生不同的ID。这种严厉的惩罚可能会阻止某个必需的键再次出现。

---

## 5.2 重复检查窗口（Repeat Last N） {#52-repeat-last-n}

| 参数 | 类型 | 默认值 |
| --- | --- | --- |
| `repeat_last_n` | int | 64 |

设置历史窗口大小，以词元为单位，重复惩罚就适用于这个窗口。

当值为 `repeat_last_n = 64` 时，历史记录中包含最多64个最近的词元。一个词可以在该窗口中的多个位置出现。

| repeat_last_n | 作用 |
| --- | --- |
| 0 | 关闭 |
| 64 | 标准窗口 |
| 256+ | 宽窗口，能够捕捉相隔较远的重复项 |
| −1 | 使用当前的上下文大小 |

---

## 5.3 存在惩罚 {#53-presence-penalty}

| 参数 | 类型 | 示例值 |
| --- | --- | --- |
| `presence_penalty` | float | −0.5, 0, 0.5 |

如果词元在窗口内出现过，就从它的 logit 中减去该系数，**只减一次**。正值降低分数，负值提高分数，零表示不生效。[llama.cpp 命令行程序（版本 `7de1119`）](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/arg.cpp#L2096-L2115)会检查两个系数是否都是有限数。不同 API 可能另有取值限制。

```
logit[token] -= presence_penalty   (if the token appeared at least once)
```

---

## 5.4 频率惩罚 {#54-frequency-penalty}

| 参数 | 类型 | 示例值 |
| --- | --- | --- |
| `frequency_penalty` | float | −0.5, 0, 0.5 |

这种分配方式**与窗口内出现的次数成正比**。假设某个词元出现了三次，其logit值为4。那么系数为0.5时，分配结果为`4 − 3 × 0.5 = 2.5`；系数为-0.5时，分配结果为`4 − 3 × (−0.5) = 5.5`，这会鼓励重复出现。

```
logit[token] -= frequency_penalty * count(token)
```

!!! analogy "生活中的例子"
    在复印店，每页的每词元的价格为两美分。每复制一份会增加两美分的费用，而复制三份则会增加六美分的费用。同样地，每个词元的出现次数也会使费用增加相同的金额。对于每页的第一个词元来说，存在惩罚相当于一次性的费用。

### 比较重复、存在和频率惩罚 {#repeat-presence-frequency-penalty}

| 属性 | [repeat_penalty](#51-repeat-penalty){.term-link} | [presence_penalty](#53-presence-penalty){.term-link} | frequency_penalty |
| --- | --- | --- | --- |
| 方法 | 根据 logit 正负号进行缩放 | 从 logit 中减去惩罚值 | 减去惩罚系数 × 出现次数 |
| 在词元出现后，是否需要根据数量进行调节？ | 否 | 否 | 是 |
| 在阻止重复订购时，如何操作？ | 减少之前已订购该菜肴的吸引力。 | 将该菜肴标记为“之前已订购”。 | 对每次之前的订购行为收取费用。 |

从中性设置开始，逐步调整各个系数。如果启用了多个惩罚，它们的效果将按照操作顺序进行组合。

---
