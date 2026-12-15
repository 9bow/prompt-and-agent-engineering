# 1. How the decoder selects the next token {#1}

## 1.1 A single generation step {#11}

At each step of the model generation process, it returns **[logits](#logits){.term-link}** - scores of the tokens, which can continue to form the response. Three operations are important during the generation process.

1. Apply the adjustments and customized transformations for scores, such as a penalty for repeated violations.
2. If the [grammar](#4-grammar-gbnf) applies, only those tokens that can continue the already given part of the response according to the rules of this grammar should be kept.
3. Select the following token, include it in the token history, and check whether it’s time to complete the generation process (for example, whether the limit for the number of response tokens has been reached).

**Example of the mask.** Suppose, at the current position of the order number, the grammar only allows digits. The mask excludes any other possible continuations, and the decoder chooses one of the allowed options. Softmax is needed at those stages where probabilities are used.

**Why is it necessary to choose a token before checking the grammar?** The list above describes what kind of token can be generated. This condition can be checked in two ways. The first way is to apply a mask to all options immediately. The second method, shown below, allows for saving on checks. In the general sample file llama.cpp, you can first select one candidate and check only that candidate.

If the grammar allows numbers, and the sampler suggests a letter, then the response will not be received. The sampler will return to the original scores for that step, apply a mask to the entire set, and repeat the sampling process. [Implementation of sampling and repeated sampling](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

```text
logits → standard filter chain and selection ─┐
       ↘ separate Mirostat path and selection ┴→ candidate → grammar check
                                                           ├─ allowed → accept
                                                           └─ rejected → mask and resample
```

In both cases, only the permitted token is added to the text. While the selection process continues, the prefix of the response remains unchanged.

## 1.2 The order of operations in a sampler chain {#12-sampler-chain}

In llama.cpp, when the command `7de1119` is executed, the stages of processing candidates are performed in the order specified below. The names of these stages correspond to the values of the `--samplers` parameter.

```text
penalties → dry → top_n_sigma → top_k → typ_p → top_p → min_p → xtc → temperature
```

[Top-N-Sigma](#top-n-sigma) uses logit distributions. `typ_p` represents the typical sampling method. Some stages remain unchanged with standard values; for example, DRY with a factor of zero. The application can change the order of these stages, and the parameters of the model can be redefined. Mirostat selects a separate branch. [Default order and values](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h#L235-L284)

**Why is the order of applying temperatures and filters important?** Dividing by a positive temperature T preserves the ranks. Therefore, the [top-K](#22-top-k) composition remains the same under other conditions. [Top-P](#23-top-p-nucleus-sampling) depends on the sum of probabilities. After eliminating the candidates, the probabilities of the remaining tokens are renormalized so that their sum equals one.

Suppose two tokens have probabilities 0.60 and 0.40 at T = 1. Set the top-P threshold to 0.70 and compare two orders of operations.

| First step | Second step | Candidates remaining |
| --- | --- | --- |
| At T = 0.25 the probabilities become approximately 0.835 and 0.165 | The first token alone reaches the 0.70 threshold | One token |
| When top-P = 0.70, both tokens are required. This is because 0.60 < 0.70. | T = 0.25 changes the probabilities of already selected tokens. | Two tokens |

**Why does lowering the temperature to 0.25 raise the first token’s probability from 0.60 to 0.835?** The calculation depends on which numbers you start with. Both approaches assume a positive temperature T and a fixed set of candidates.

- If you have **logits**, divide each by T and apply softmax.
- If the probabilities when **T = 1** are already known, then we raise each of these probabilities to the power of `1/T`, and then divide the result by the sum of all these numbers.

Why does it result in the same value? For logit z, the expression `exp(z / T) = exp(z)^(1/T)` is used. The original probabilities also have a common denominator. When taking the exponent, it changes in the same way for all values, and it gets reduced when divided by the sum of all values.

At a temperature of T = 0.25, the exponent is equal to `1 / 0.25 = 4`. For the leader, we get `0.6⁴ / (0.6⁴ + 0.4⁴) ≈ 0.835`. For the second candidate, the remaining amount is `1 − 0.835 = 0.165`.

---
