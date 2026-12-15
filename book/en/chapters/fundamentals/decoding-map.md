# Concept map for decoding parameters {#vi-params}

This map serves as a reference guide. When reading it for the first time, go to [Explanation of Decoding](#llamacpp). After getting familiar with the filters, return to the map to find the desired term or clarify the [order of operations in llama.cpp](#12-sampler-chain).

**Parameter groups.** The map groups settings by purpose. Their position on the map says nothing about the order in which the decoder applies them. Logit bias (`logit_bias`) adds an offset to the logit for a particular token ID. The DRY penalty depends on the length of a repeated sequence. A grammar rules out invalid continuations. With greedy decoding, the remaining token with the highest score wins.

!!! map-legend ""
    - **Adjusting logits**{.logit-mod}
    - **Structural filter**{.struct}
    - **Distribution**{.dist}
    - **Filtering candidates**{.filter}
    - **Repeat penalties**{.penalty}
    - **Monitoring**{.ctrl}

!!! decoding-stage "Initial scores"
    - [`logits` Logits (vector of scores)](#logits){.logit-mod}

!!! decoding-stage "Biases and penalties"
    - [`mod` Logit Bias](#71-logit-bias){.logit-mod}
    - [`pen` Repeat Penalty](#51-repeat-penalty){.penalty}
    - [`pen` Presence Penalty](#53-presence-penalty){.penalty}
    - [`pen` Frequency Penalty](#54-frequency-penalty){.penalty}

!!! decoding-stage "Checking eligibility"
    - [`gram` GBNF Grammar](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "Probabilities"
    - [`prob` Softmax (logits → P)](#softmax){.dist}

!!! decoding-stage "Standard sampling stages after penalties"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` Temperature](#21-temperature){.dist}

!!! decoding-stage "Token selection"
    - [`ctrl` Greedy (argmax)](#greedy){.ctrl}
    - [`ctrl` Seed](#seed){.ctrl}
    - [`alt` Mirostat (alternative)](#72-mirostat){.ctrl}

!!! decoding-stage "Stopping"
    - [`stop` EOS Token](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` Stop sequences](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

Grammar checks the validity of the selected token. If necessary, it participates in re-sampling. Softmax uses stages that require probabilities. [Example of the impact of order](#12-sampler-chain)

### How decoding parameters interact in llama.cpp {#decoding-interactions}

The table shows the typical configuration of the common sampler, as well as a separate branch of Mirostat. The colors indicate compatible structural constraints and combinations. It’s important to consider the order in which these constraints are applied, or the overall narrowing of the choices available. In this separate branch, after the temperature is determined, [Mirostat v2](#mirostat-v1-vs-v2) takes action. It selects tokens based on the threshold of surprise, and updates this threshold after each selection.

|  | [Temp](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [Grammar](#4-grammar-gbnf){.term-link} | [Rep.Pen](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Temperature](#21-temperature){.term-link}** | - {.rel-cell-neutral} | Rank is preserved for T > 0 {.rel-cell-neutral} | Order matters {.rel-cell-conflict} | Order matters {.rel-cell-conflict} | T = 0 is also valid {.rel-cell-synergy} | The penalty changes scores {.rel-cell-neutral} | Apply temperature before Mirostat {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | Rank is preserved for T > 0 {.rel-cell-neutral} | - {.rel-cell-neutral} | Two cutoffs {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | k = 1 is also valid {.rel-cell-synergy} | The penalty can change which token leads {.rel-cell-neutral} | This branch skips top-K {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | Order matters {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | - {.rel-cell-neutral} | Two cutoffs {.rel-cell-conflict} | Compatible {.rel-cell-synergy} | Probability mass changes {.rel-cell-neutral} | This branch skips top-P {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | Order matters {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | - {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | The threshold changes {.rel-cell-neutral} | This branch skips min-P {.rel-cell-neutral} |
| **[Grammar](#4-grammar-gbnf){.term-link}** | T = 0 is also valid {.rel-cell-synergy} | k = 1 is also valid {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | - {.rel-cell-neutral} | Choose among valid candidates {.rel-cell-neutral} | Compatible {.rel-cell-synergy} |
| **[Repeat Penalty](#51-repeat-penalty){.term-link}** | The penalty changes scores {.rel-cell-neutral} | The penalty can change which token leads {.rel-cell-neutral} | Probability mass changes {.rel-cell-neutral} | The threshold changes {.rel-cell-neutral} | Choose among valid candidates {.rel-cell-neutral} | - {.rel-cell-neutral} | This branch skips penalties {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | Apply temperature before Mirostat {.rel-cell-neutral} | This branch skips top-K {.rel-cell-neutral} | This branch skips top-P {.rel-cell-neutral} | This branch skips min-P {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | This branch skips penalties {.rel-cell-neutral} | - {.rel-cell-neutral} |

For example, if a penalty for repetition is applied before the Top-K, it can change the order of tokens based on their scores. This, in turn, can affect the choice made even when k = 1. If the structure is limited by grammar rules, the greedy algorithm will choose a permissible continuation. [Example with GBNF](#11-temperature00-top_k1-grammar)

---
