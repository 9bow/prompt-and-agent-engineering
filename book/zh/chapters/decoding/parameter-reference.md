# 附录 A　解码参数速查表 {#appendix-a}

这些数值描述了修订版 `7de1119` 时常见的 llama.cpp 设置。特定的部署可能会使用特定于模型的数值或服务器覆盖值。生成参数使用本地的 `/completion` 字段名称。上下文大小是一个启动选项。 [来源的参数申报](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h)

| 参数 | 类型 | 默认值 | 取值或说明 | 用途 |
| --- | --- | --- | --- | --- |
| `temperature` | float | 0.8 | 0.0–2.0+ | 缩放 [logits](#logits){.term-link} |
| `top_k` | int | 40 | 0（关闭）或正整数 | 按排名截断 |
| `top_p` | float | 0.95 | 0.0 – 1.0 | 核[采样](#sampling){.term-link} |
| `min_p` | float | 0.05 | 0.0–1.0 | 相对于最高概率的阈值 |
| `typical_p` | float | 1.0 | 0.0 – 1.0 | 典型采样 |
| [`top_n_sigma`](#top-n-sigma) | float | −1 | n ≤ 0 时关闭 | 基于 logits 标准差的阈值 |
| `repeat_penalty` | float | 1.0 | 1 时关闭，大于 1 时抑制重复 | 词元重复惩罚 |
| `repeat_last_n` | int | 64 | 0 时关闭，−1 使用上下文大小 | 历史窗口的词元数 |
| `presence_penalty` | float | 0.0 | 0 时关闭 | [出现过就调整一次](#53-presence-penalty) |
| `frequency_penalty` | float | 0.0 | 0 时关闭 | [每次出现都累计调整](#54-frequency-penalty) |
| `mirostat` | int | 0 | 0, 1, 2 | [Mirostat](#72-mirostat){.term-link} 模式 |
| `mirostat_tau` | float | 5.0 | 比特/词元 | 目标平均自信息量 |
| `mirostat_eta` | float | 0.1 | 0.0–1.0 | 调整速率 |
| `seed` | int | −1 | −1 表示随机初始化 | 伪随机数生成器的初始状态 |
| `n_predict` | int | −1 | −1 表示取消此限制 | 最多生成的词元数。其他停止条件仍然有效。 |
| `stop` | 字符串数组 | [] | — | 停止序列 |
| `grammar` | 字符串 | "" | — | [GBNF](#4-grammar-gbnf){.term-link} 语法 |
| `logit_bias` | 二元组数组 | `[]` | ID 与数值偏置或 `false` 组成的对 | 调整分数或禁用词元 |
| `dry_multiplier` | float | 0.0 | 0.0–∞ | [DRY](#73-dry-dont-repeat-yourself){.term-link} 惩罚 |
| `xtc_threshold` | float | 0.1 | 0.0–1.0 | XTC 阈值 |
| `xtc_probability` | float | 0.0 | 0.0–1.0 | XTC 概率 |
| `dynatemp_range` | float | 0.0 | 0.0–∞ | 动态温度范围 |
| `n_ctx`（命令行 `--ctx-size`） | int | 0 | 0 表示使用模型的值 | 工作上下文大小 |

---

## 选择词元的其他方法 {#additional-samplers}

在复制现有配置或运行特定实验时，这些参数非常有用。进行基线比较时，首先设定[温度和候选项](#2-sampling)。

**这一步还有多少不确定性？**概率为 p 的词元的自信息量是 `−log₂ p` 比特。**熵**是下一个词元所有可能取值的平均自信息量。将每个词元的自信息量乘以其概率，再把结果相加。

| 概率 | 每个词元的自信息量 | 熵 |
| --- | --- | --- |
| P(A) = 1 | −log₂ 1 = 0 比特 | 1 × 0 = 0 比特 |
| P(A) = ½, P(B) = ½ | −log₂ ½ = 1 比特 | ½ × 1 + ½ × 1 = 1 比特 |

第一种情况中已经知道下一个词元是什么。第二种情况中，1 比特足以指明下一个词元是两者中的哪一个。即使熵为零，回答也可能是错的。例如，语法约束可能只留下一个合法的词元。

!!! analogy "生活中的例子"
    从袋子里随机摸一个球。如果全是白球，事先就知道颜色。如果白球和蓝球各占一半，问一句“是白色吗？”，得到“是”或“否”就能确定颜色。这对应表中的 0 比特和 1 比特。

### 动态温度 {#dynamic-temperature}

在`llama.cpp`中，动态温度会根据当前分布的熵进行调整。

| 参数 | 用途 |
| --- | --- |
| `dynatemp_range` | 围绕基础温度的变动范围 |
| `dynatemp_exponent` | 适应曲线的指数 |

对于两个候选项，最大熵为1比特。对于n个候选项，则为`log₂ n`比特。当有多个候选项时，[llama.cpp会将熵值除以这个最大值进行划分](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L2153-L2171)。 使用默认指数时，该分数越接近1，温度就越接近其范围的上限。如果只剩下一个候选项，改变温度就无法影响选择结果。

---

## 2.2a. Top-N-Sigma 与 logits 的离散程度 {#top-n-sigma}

[Top-K](#22-top-k) 限制候选项的数量。在 `top_n_sigma` 中，n 表示标准差的倍数。在本书检查的版本中，llama.cpp 计算可用 logits 的最大值和标准差 σ，跳过已被屏蔽为 `−∞` 的值。若 n > 0，则保留分数**大于或等于 `max_logit − n × σ`** 的候选项。若 n ≤ 0，此阶段不生效。默认值为 n = −1。[Top-N-Sigma 实现](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L3210-L3246)

取 logit 为 `[4, 3, 2, 1, 0]`。它们的均值为 2，标准差为 `√((4 + 1 + 0 + 1 + 4) / 5) = √2 ≈ 1.41`。下面的每一行都对该输入应用一个不同的设置。

| 设置 | 选择规则 | 存活下来的 logit 值 |
| --- | --- | --- |
| `top_n_sigma = 1` | 阈值 `4 − 1.41 ≈ 2.59` | 4 和 3 |
| `top_n_sigma = 2` | 阈值 `4 − 2 × 1.41 ≈ 1.17` | 4、3 和 2 |
| `top_k = 2` | 得分最高的两个位置 | 4 和 3 |

较大的正 n 值会降低阈值。当 logit 值相等时，σ = 0，而 `top_n_sigma = 1` 会保留所有五个位置。当 `top_k = 2` 时，只有两个位置能够存活。[Top-P](#23-top-p-nucleus-sampling) 提供了基于累积概率质量的另一种标准。

!!! analogy "生活中的例子"
    **选择接力队。**教练可以挑选速度最快的两名运动员。另一种选择是挑选那些与得分最高的词元相差不远的人，这个差距是根据今天的成绩来确定的。如果所有运动员的成绩相同，那么按照第二条规则来挑选队员即可。在采样器中，较大的 logit 值意味着更好的结果，而 n 则决定了候选项与得分最高的词元的差距有多大。

---

## 2.5 局部典型采样（Locally Typical Sampling） {#25-typical-sampling-locally-typical-sampling}

| 参数 | 类型 | 默认值 | 禁用功能 |
| --- | --- | --- | --- |
| `typical_p` | 浮点 (0-1) | 1.0 | 1.0 |

比较每个候选项的**惊讶度**与[分布熵](#additional-samplers)。绝对差异越小，该词元在列表中的位置就越靠前。采样器按照这个顺序累积概率质量，使用`typical_p`作为阈值。在有两个同等可能性的词元的例子中，每个词元的惊讶度等于其分布熵，因此从这一角度来看，这两个词元具有相同的典型性。 [Implementation in llama.cpp](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L1917-L1965)

!!! analogy "生活中的例子"
    在 10 天的通勤中，有 5 天用了 20 分钟，3 天用了 30 分钟，2 天用了 55 分钟。最常见的用时是 20 分钟，按出现次数加权的平均用时却是 30 分钟。典型采样会把意外程度最接近按概率加权的平均值的词元排在前面。

| typical_p | 作用 |
| --- | --- |
| 1.0 | 关闭 |
| 0.9–0.99 | 对非典型词元的轻度过滤 |
| 0.5–0.8 | 明显的限制 |
| &lt;0.5 | 激进的过滤 |

> 当某个特定标签很重要时，需要检查其第一个词元在常规采样过程中是否仍然有效。即使是最有可能出现的词元也可能超出截断值范围。

---

## 2.6 无尾采样（历史参数） {#26-tail-free-sampling-tfs}

无尾采样估计，其中递减概率序列进入其尾部并将其切断。较旧的配置可能指定为`tfs_z`。在所检查的版本中，这种采样器在常见的lamsa.cpp CLI中并不存在。在移植旧预设时，请检查构建输出的`--help`中的支持阶段。

---

## 2.7 XTC（排除排名靠前的选项） {#27-xtc-exclude-top-choices}

| 参数 | 类型 | 默认值 |
| --- | --- | --- |
| `xtc_threshold` | float | 0.10 |
| `xtc_probability` | float | 0.0( 关闭) |

当XTC触发时，如果多个候选项都通过了阈值，那么会移除该组中概率最高的候选项，同时至少保留一个成员。如果只有一个词元通过了阈值，那么根据这条规则就没有什么需要排除的候选项了。

**XTC是实验性工具**。请在自己的请求中测试它。不合适的设置可能会显著降低测试质量。

---
