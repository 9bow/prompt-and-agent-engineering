# 7. 专用参数参考 {#7}

## 7.1 Logit 偏置 {#71-logit-bias}

| 参数 | 类型 | 用途 |
| --- | --- | --- |
| `logit_bias` | 二元组数组 | 在原生的`/completion`中，`[token_id, bias]`会调整一个词元的分数，而`[token_id, false]`则禁止。 |

在修改 logit 时应用，发生在**[采样](#sampling){.term-link}之前**。

```
logit[token_id] += bias_value
```

| 偏置 | 作用 | 生活中的例子 |
| --- | --- | --- |
| 较大的正值 | 提高某个合法词元的分数 | 将某个词元置于显眼的位置 |
| +5 至 +10 | 强烈偏好 | 推广牛奶产品，并对其进行打折促销 |
| +1 至 +3 | 轻微偏好 | 将牛奶摆放在收银台附近 |
| 0 | 无变化 | 保持货架原状不变 |
| −1 至 −3 | 轻微抑制 | 将牛奶放在高架子上 |
| 原生 API 中的 `false` | 排除该词元 | 从架子上取下物品 |

标识符取决于分词器。例如，`"logit_bias": [[123, -2.0]]`会降低词元123的得分。一个单词可能包含多个词元，或者有一个包含前置空格的变体。 [llama-server参数格式](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 7.2 Mirostat {#72-mirostat}

Mirostat通过反馈来调整采样方式。在生成一个词元后，它会将该词元的意外程度`−log₂ p`与目标平均值`tau`进行比较，并相应地更新其阈值。每个词元的平均意外程度为5位，对应的困惑度为`2⁵ = 32`。这是一个控制目标。单个简短的响应可能具有不同的平均意外程度。 [Basu et al., Mirostat](https://arxiv.org/abs/2007.14966)

| 参数 | 类型 | 用途 |
| --- | --- | --- |
| `mirostat` | int | 模式 0 = 关闭，1 = v1，2 = v2 |
| `mirostat_tau` | float | 目标平均意外程度，默认值为每个词元5位 |
| `mirostat_eta` | float | 调整速率（0.1） |

### Mirostat v1 与 v2 的比较 {#mirostat-v1-vs-v2}

- **v1** 估计分布的形态，并选择一个候选项目计数 k。
- **v2** 根据当前的惊喜阈值筛选候选项目，并在抽取后调整该阈值。

### 兼容性 {#_10}

对于 `mirostat = 1` 或 `2`，共同的采样器会构建一个单独的“温度 → Mirostat”分支。普通的 top-K、top-P 和 min-P 链不会在该分支中运行。活跃的语法仍然会检查词元的有效性。严格的约束可能会只留下一个选择。 [建造两个分行](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

---

## 7.3 DRY（避免重复） {#73-dry-dont-repeat-yourself}

| 参数 | 类型 | 用途 |
| --- | --- | --- |
| `dry_multiplier` | float | 惩罚乘数（0时禁用DRY功能） |
| `dry_base` | float | 指数型惩罚的基础值（1.75） |
| `dry_allowed_length` | int | 不施加惩罚的重复长度限制 |
| `dry_penalty_last_n` | int | 回顾窗口期 |
| `dry_sequence_breakers` | 字符串数组 | 使用分隔符（如换行符）来结束匹配。一个分隔符可以跨越多个词元。 |

DRY能够检测**重复序列**（n-gram），并对这些序列进行指数型惩罚。虽然[repeat_penalty](#51-repeat-penalty){.term-link}是针对单个词元进行惩罚的，但DRY则是针对**重复模式**进行惩罚的。

!!! analogy "生活中的例子"
    编辑可能会在一个页面上多次看到“为什么”这个词。它可以被放在不同的句子中。如果作者再次以“为什么在这个特定的日子里”开始一段较长的演讲，那么这个重复的词组就值得引起注意。同样，DRY也会考虑重复序列的长度。

尝试使用具有代表性的文本。这种设置是否能够在保留必要的引文和固定表达的同时，避免不必要的重复？

---

## 7.4 惩罚与换行符 {#74-penalties-n-}

在本次修订中，常见的CLI没有`no_penalize_nl`标志。如果格式需要换行，请在语法中体现出来。为了避免在行边界处重复跟踪代码，可以使用`dry_sequence_breakers`。此设置专门用于解决DRY问题。

---
