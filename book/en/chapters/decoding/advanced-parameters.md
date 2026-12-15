# 7. Reference guide to specialized decoding parameters {#7}

## 7.1 Adjusting the score of a specific token (logit bias) {#71-logit-bias}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `logit_bias` | Array of pairs | In the native `/completion` method, the pair `[token_id, bias]` changes the score of the token. The pair `[token_id, false]` disables the token. |

The parameter `logit_bias` adds a specified offset to the logit score of the given token, before making the [choice of continuation](#sampling).

```
logit[token_id] += bias_value
```

| Bias | Effect | Everyday example |
| --- | --- | --- |
| Large positive value | Raises the score of an allowed token | A product on prominent display |
| +5..+10 | Strong preference | Milk on prominent display at a discount |
| +1..+3 | Mild preference | Milk a little closer to the checkout |
| 0 | No change | The usual shelf |
| -1..-3 | Mild suppression | Milk on a high shelf, just out of easy reach |
| `false` in the native API | Excludes the token | The product is off the shelf |

The numerical identifier of the token for setting `logit_bias` depends on the tokenizer used in the model. For example, `"logit_bias": [[123, -2.0]]` reduces the score of the token 123. The same word can be represented by multiple tokens, or it can have a variant with a space at the beginning. [Parameter format in llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 7.2 How Mirostat controls average token surprisal {#72-mirostat}

Mirostat adapts its choices based on feedback. After issuing a token, the algorithm compares its surprisal `−log₂ p` with the target average value `tau`, and updates the threshold accordingly. For an average surprisal of 5 bits per token, the corresponding perplexity is `2⁵ = 32`. This is the goal of the regulator. Therefore, a short separate response can yield a different value. [Basu et al., Mirostat](https://arxiv.org/abs/2007.14966)

| Parameter | Type | Purpose |
| --- | --- | --- |
| `mirostat` | int | Mode (0 = off, 1 = v1, 2 = v2) |
| `mirostat_tau` | float | The target average surprisal is, by default, 5 bits per token. |
| `mirostat_eta` | float | Adaptation rate (0.1) |

### Comparing Mirostat v1 and v2 {#mirostat-v1-vs-v2}

- **v1** evaluates the form of distribution and selects the number of candidates, k.
- **v2** eliminates candidates who do not meet the current threshold of surprise, and adjusts the threshold after the selection process is completed.

**What is the probability involved in the feedback process?** In the implementation of Mirostat v2, in llama.cpp, after eliminating the candidates, the probabilities of the remaining tokens are renormalized. To update the threshold, the probability of the selected token is taken into account in this distribution. For example, let’s assume that before elimination, the probabilities of two tokens were 0.75 and 0.25. If only the first token remains, its new probability will be `0.75 / 0.75 = 1`. The surprise for updating the threshold is then `−log₂ 1 = 0` bits.

### How Mirostat interacts with other llama.cpp samplers {#_10}

In the common sampler, when `mirostat = 1` or `2`, a separate branch is created called “temperature → MiroStat”. The usual sequence of operations involving top-K, top-P, and min-P is not performed in this branch. With an active grammar, the validity of the token is still checked. With strict restrictions, the choice can be limited to just one option. [Construction of both branches](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

---

## 7.3 Penalizing repeated token sequences (DRY, Don't Repeat Yourself) {#73-dry-dont-repeat-yourself}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `dry_multiplier` | float | Penalty multiplier (0 = off) |
| `dry_base` | float | Base of the exponential penalty (1.75) |
| `dry_allowed_length` | int | The length of the repetition that does not result in a penalty |
| `dry_penalty_last_n` | int | Lookback window |
| `dry_sequence_breakers` | Array of strings | The coincidence ends at the separator, for example, when translating a line of text. The separator can occupy several tokens. |

DRY identifies **repeating sequences**(n-grams) and penalizes them exponentially. Unlike [repeat_penalty](#51-repeat-penalty){.term-link}, DRY works not with individual tokens, but with **repeating patterns**.

!!! analogy "Everyday analogy"
    The editor notices the word “why” appearing several times on the page. It can be appropriate in various sentences. If the author starts a long sentence with “why exactly on this day”, the editor will notice the repetition of this word throughout the sentence. In this way, DRY takes into account the length of repeated sequences.

Please check the sample text to see if the penalty reduces unwanted repetitions and preserves the necessary quotes and consistent expressions.

---

## 7.4 Penalties for repeated newline tokens {#74-penalties-n-}

The command-line interface of llama.cpp with the commit hash `7de1119` does not have the `no_penalize_nl` flag. If line breaks are required by the format, consider using them in the grammar. If DRY should stop searching for repeated segments at the end of a line, use `dry_sequence_breakers`. This setting relates to DRY.

---
