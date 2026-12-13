# 解码参数图 {#vi-params}

这张图可供查阅。初读时建议先看[解码过程](#llamacpp)，了解过滤器之后，再回来查术语或核对 [llama.cpp 中的执行顺序](#12-sampler-chain)。

**参数分组。**下图按用途分组，图中位置不代表执行顺序。`logit_bias` 给指定词元 ID 对应的 logit 加上一个偏移量。DRY 惩罚取决于重复词元序列的长度。语法排除不合法的续写后，贪心解码选择允许的词元中得分最高的一个。

!!! map-legend ""
    - **Logit 变换**{.logit-mod}
    - **结构约束**{.struct}
    - **概率分布**{.dist}
    - **候选项过滤**{.filter}
    - **重复惩罚**{.penalty}
    - **控制**{.ctrl}

!!! decoding-stage "原始分数"
    - [`logits` Logits（分数向量）](#logits){.logit-mod}

!!! decoding-stage "偏置与惩罚"
    - [`mod` Logit 偏置](#71-logit-bias){.logit-mod}
    - [`pen` 重复惩罚](#51-repeat-penalty){.penalty}
    - [`pen` 存在惩罚](#53-presence-penalty){.penalty}
    - [`pen` 频率惩罚](#54-frequency-penalty){.penalty}

!!! decoding-stage "合法性检查"
    - [`gram` GBNF 语法](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "概率"
    - [`prob` Softmax (logits → P)](#softmax){.dist}

!!! decoding-stage "常规采样链中惩罚之后的各阶段"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` 温度](#21-temperature){.dist}

!!! decoding-stage "选择词元"
    - [`ctrl` 贪心解码（argmax）](#greedy){.ctrl}
    - [`ctrl` 随机种子](#seed){.ctrl}
    - [`alt` Mirostat（独立分支）](#72-mirostat){.ctrl}

!!! decoding-stage "停止"
    - [`stop` EOS 词元](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` 停止序列](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

语法检查选中的词元是否合法，必要时参与重新采样。需要概率的阶段使用 softmax。[顺序影响结果的例子](#12-sampler-chain)

### 参数如何相互影响 {#decoding-interactions}

下表描述通用采样器的常规链及其独立的 Mirostat 分支。颜色标出兼容的结构约束，以及需要注意顺序或累积过滤效果的组合。在独立分支中，[Mirostat v2](#mirostat-v1-vs-v2) 在温度调整之后运行，按自信息量阈值过滤词元，每次选择后更新阈值。

|  | [温度](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [语法](#4-grammar-gbnf){.term-link} | [重复惩罚](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[温度](#21-temperature){.term-link}** | — {.rel-cell-neutral} | T > 0 时排序不变 {.rel-cell-neutral} | 顺序影响结果 {.rel-cell-conflict} | 顺序影响结果 {.rel-cell-conflict} | 可用 T = 0 {.rel-cell-synergy} | 惩罚改变分数 {.rel-cell-neutral} | 先应用 T，再用 Mirostat {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | T > 0 时排序不变 {.rel-cell-neutral} | — {.rel-cell-neutral} | 双重筛选 {.rel-cell-conflict} | 双重筛选 {.rel-cell-conflict} | 可用 k = 1 {.rel-cell-synergy} | 第一名可能改变 {.rel-cell-neutral} | 跳过 Top-K {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | 顺序影响结果 {.rel-cell-conflict} | 双重筛选 {.rel-cell-conflict} | — {.rel-cell-neutral} | 双重筛选 {.rel-cell-conflict} | 兼容 {.rel-cell-synergy} | 概率质量改变 {.rel-cell-neutral} | 跳过 Top-P {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | 顺序影响结果 {.rel-cell-conflict} | 双重筛选 {.rel-cell-conflict} | 双重筛选 {.rel-cell-conflict} | — {.rel-cell-neutral} | 兼容 {.rel-cell-synergy} | 阈值改变 {.rel-cell-neutral} | 跳过 Min-P {.rel-cell-neutral} |
| **[语法](#4-grammar-gbnf){.term-link}** | 可用 T = 0 {.rel-cell-synergy} | 可用 k = 1 {.rel-cell-synergy} | 兼容 {.rel-cell-synergy} | 兼容 {.rel-cell-synergy} | — {.rel-cell-neutral} | 从合法候选中选择 {.rel-cell-neutral} | 兼容 {.rel-cell-synergy} |
| **[重复惩罚](#51-repeat-penalty){.term-link}** | 惩罚改变分数 {.rel-cell-neutral} | 第一名可能改变 {.rel-cell-neutral} | 概率质量改变 {.rel-cell-neutral} | 阈值改变 {.rel-cell-neutral} | 从合法候选中选择 {.rel-cell-neutral} | — {.rel-cell-neutral} | 跳过惩罚 {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | 先应用 T，再用 Mirostat {.rel-cell-neutral} | 跳过 Top-K {.rel-cell-neutral} | 跳过 Top-P {.rel-cell-neutral} | 跳过 Min-P {.rel-cell-neutral} | 兼容 {.rel-cell-synergy} | 跳过惩罚 {.rel-cell-neutral} | — {.rel-cell-neutral} |

在 top-K 之前施加惩罚，即使 k = 1，第一名也可能改变。如果启用了语法，贪心解码会选择合法的续写。[GBNF 示例](#11-temperature00-top_k1-grammar)

---
