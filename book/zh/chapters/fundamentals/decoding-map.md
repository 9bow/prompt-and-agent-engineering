# 解码参数关系图 {#vi-params}

请使用这张地图作为参考。如果你是对采样技术不熟悉，可以从[解码的工作原理](#llamacpp)开始学习。一旦你掌握了相关滤镜的使用方法，再回来查阅某个术语，或者查看[llama.cpp 中的操作顺序](#12-sampler-chain)。

**参数组。** 该映射根据用途对参数进行分组。它们在映射中的位置并不表示解码器应用这些参数的顺序。logit 偏置（`logit_bias`）为特定词元 ID 对应的 logit 值增加了偏移量。DRY 惩罚取决于重复序列的长度。语法规则排除了无效的延续方式。在贪心解码模式下，得分最高的剩余词元将获胜。

!!! map-legend ""
    - **调整 logit 参数**{.logit-mod}
    - **结构滤波器**{.struct}
    - **概率分布**{.dist}
    - **筛选候选人**{.filter}
    - **重复惩罚**{.penalty}
    - **监控**{.ctrl}

!!! decoding-stage "初始得分"
    - [`logits` logit（得分向量）](#logits){.logit-mod}

!!! decoding-stage "偏置与惩罚"
    - [`mod` logit 偏置](#71-logit-bias){.logit-mod}
    - [`pen` 重复惩罚](#51-repeat-penalty){.penalty}
    - [`pen` 存在惩罚](#53-presence-penalty){.penalty}
    - [`pen` 频率惩罚](#54-frequency-penalty){.penalty}

!!! decoding-stage "检查候选词元是否符合条件"
    - [`gram` GBNF 语法](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "概率"
    - [`prob` softmax（logit → P）](#softmax){.dist}

!!! decoding-stage "施加惩罚后的常规采样步骤"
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
    - [`alt` Mirostat（备选路径）](#72-mirostat){.ctrl}

!!! decoding-stage "停止生成"
    - [`stop` EOS 词元](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` 停止序列](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

语法检查所选词元的有效性。如有必要，它会参与重新采样过程。Softmax 使用需要概率的阶段。[顺序影响的示例](#12-sampler-chain)

### llama.cpp 中各解码参数如何相互影响 {#decoding-interactions}

表格展示了标准的采样器链以及独立的 Mirostat 分支。颜色高亮显示了那些结构约束兼容的情况，以及那些顺序或多种滤镜组合效果至关重要的组合。在独立的分支中，[Mirostat v2](#mirostat-v1-vs-v2)在温度缩放之后运行。它使用感知阈值来过滤词元，并在每次选择后更新该阈值。

|  | [温度](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [语法](#4-grammar-gbnf){.term-link} | [重复惩罚](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[温度](#21-temperature){.term-link}** | - {.rel-cell-neutral} | 当 T > 0 时，排名会被保留下来。 {.rel-cell-neutral} | 顺序非常重要 {.rel-cell-conflict} | 顺序非常重要 {.rel-cell-conflict} | T=0 也是可行的。 {.rel-cell-synergy} | 处罚的变化会影响得分。 {.rel-cell-neutral} | 在 Mirostat 之前应用温度值 {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | 当 T > 0 时，排名会被保留下来。 {.rel-cell-neutral} | - {.rel-cell-neutral} | 两个临界值 {.rel-cell-conflict} | 两个临界值 {.rel-cell-conflict} | k = 1 也是有效的。 {.rel-cell-synergy} | 惩罚可以改变哪个词元成为主导 {.rel-cell-neutral} | 此分支跳过 top-K {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | 顺序非常重要 {.rel-cell-conflict} | 两个临界值 {.rel-cell-conflict} | - {.rel-cell-neutral} | 两个临界值 {.rel-cell-conflict} | 兼容性 {.rel-cell-synergy} | 概率质量发生了变化 {.rel-cell-neutral} | 此分支跳过 top-P {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | 顺序非常重要 {.rel-cell-conflict} | 两个临界值 {.rel-cell-conflict} | 两个临界值 {.rel-cell-conflict} | - {.rel-cell-neutral} | 兼容性 {.rel-cell-synergy} | 阈值已经发生变化 {.rel-cell-neutral} | 此分支跳过 min-P {.rel-cell-neutral} |
| **[语法](#4-grammar-gbnf){.term-link}** | T=0 也是可行的。 {.rel-cell-synergy} | k = 1 也是有效的。 {.rel-cell-synergy} | 兼容性 {.rel-cell-synergy} | 兼容性 {.rel-cell-synergy} | - {.rel-cell-neutral} | 从有效的候选人中进行选择 {.rel-cell-neutral} | 兼容性 {.rel-cell-synergy} |
| **[重复惩罚](#51-repeat-penalty){.term-link}** | 调整词元得分 {.rel-cell-neutral} | 排名第一的词元可能改变 {.rel-cell-neutral} | 累计概率可能改变 {.rel-cell-neutral} | 阈值可能改变 {.rel-cell-neutral} | 从允许的词元中选择 {.rel-cell-neutral} | - {.rel-cell-neutral} | 该分支不应用重复惩罚 {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | 在 Mirostat 之前应用温度值 {.rel-cell-neutral} | 此分支跳过 top-K {.rel-cell-neutral} | 此分支跳过 top-P {.rel-cell-neutral} | 此分支跳过 min-P {.rel-cell-neutral} | 兼容性 {.rel-cell-synergy} | 这个分支避免了惩罚的发生。 {.rel-cell-neutral} | - {.rel-cell-neutral} |

例如，如果在处理前 K 个词元之前就施加了重复惩罚，根据它们的得分，词元的顺序可能会发生变化。这反过来会影响即使当 k=1 时的选择。如果结构受到语法规则的限制，贪心解码会选择一个可行的继续方式。[以 GBNF 为例](#11-temperature00-top_k1-grammar)

---
