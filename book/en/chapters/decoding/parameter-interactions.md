# 9. Interactions between decoding parameters {#9}

## 9.1 Combining filters, penalties, and temperature in llama.cpp {#91}

**For practice.** Remember the criteria used to select tokens for filters [top-P](#23-top-p-nucleus-sampling) and [min-P](#24-min-p). For §9.1, a calculator is sufficient. After each filter, calculate the probabilities of the remaining tokens. Divide the probability of each token by the total probability of all tokens.

| Combination | What happens in the standard llama.cpp chain |
| --- | --- |
| `temperature=0` and `top_k=1` | The Top-K method leaves the leader in its own stage. The zero temperature method selects the leader later on, after the intermediate filters have been applied. |
| Greedy decoding with [GBNF](#4-grammar-gbnf) | The highest-scoring valid continuation wins. |
| `top_k` and `top_p` | The first one limits the number of candidates. The second one retains the prefix with the desired probability mass. |
| `top_k=1` and `repeat_penalty` | Applying the penalty before top-K can change the winner. |
| [Mirostat](#72-mirostat) and top-K/top-P | The Mirostat branch bypasses the standard chain. |
| Mirostat and grammars | The grammar still determines what is permissible. |
| `top_p` and `min_p` | In the standard order of top-P → min-P, candidates who pass both filters individually remain eligible. |
| Penalties and JSON | A penalty can influence the preference among allowed continuations, including structural tokens. |

**When two ways of choosing a winner disagree.** Suppose A, B, C and D have probabilities ½, ¼, ⅛ and ⅛. Enable locally typical sampling with `typical_p = 0.2` and turn off all filters except typical sampling and top-K. Allow the samplers to retain just one candidate. Typical sampling starts with the token whose surprisal is closest to the mean. For A, B, C and D, surprisal (−log₂ p) is 1, 2, 3 and 3 bits respectively. Weighting by probability gives a mean of 1.75 bits. B is closest at 2 bits (see Appendix A, §2.5 for the calculation).

- With `top_k = 1`, only A reaches the typical sampler, so A wins.
- With `top_k = 4`, all four tokens reach the typical sampler. B’s probability of 0.25 alone exceeds the threshold of 0.2. Only B remains. At `temperature = 0`, the decoder selects B.

Both runs use the same order of operations. If you disable typical sampling, both settings in this example give A.

**Four tokens, two levels of filtering.** Let the probabilities of A, B, C, and D be 0.50, 0.30, 0.15, and 0.05 respectively. Set [top-P](#23-top-p-nucleus-sampling) to 0.60 and [min-P](#24-min-p) to 0.40. Other transformations are disabled. It is allowed to keep only one token.

| Filter used alone | How the threshold works | Surviving tokens |
| --- | --- | --- |
| Top-P only | In A, it’s only 0.50. Together, A and B add up to 0.80, which is already above 0.60. | A, B |
| Min-P only | The threshold is equal to 0.40 × 0.50 = 0.20. In C and D, the probability is below the threshold. | A, B |

In this example, both filters have left only tokens A and B. The sum of their initial probabilities is `0.50 + 0.30 = 0.80`. To make the sum of their probabilities equal to 1 again, we divide both values by 0.80. We get `P(A) = 0.625` and `P(B) = 0.375`. Which filter should be applied now?

!!! analogy "Everyday analogy"
    Suppose four dishes get 50, 30, 15 and 5 votes. Remove the last two dishes and their votes. The leading dish now has 50 of the remaining 80 votes, enough to cross the 60% threshold on its own.

In the [standard llama.cpp sampler chain](#12-sampler-chain), min-P follows top-P. Its threshold is `0.40 × 0.625 = 0.25`. If you reverse the order, top-P runs second with a threshold of 0.60.

```{.text .ascii-diagram role="img" aria-label="Starting from A, B, C and D, either first filter retains A and B. After top-P, B passes min-P because 0.375 exceeds 0.25. After min-P, top-P sees A with probability 0.625."}
                  A, B, C, D
                 /          \
          top-P = 0.60      min-P = 0.40
               |                  |
              A, B               A, B
               |                  |
          min-P = 0.40      top-P = 0.60
          B passes          A alone suffices
          0.375 >= 0.25     0.625 >= 0.60
               |                  |
               v                  v
              A, B                A
```

Why does the permutation of top-P and min-P determine whether token B will remain among the candidates? The ratio of its probability to the probability of the leader remains the same: `0.30 / 0.50 = 0.375 / 0.625 = 0.60`. Therefore, the renormalization does not change the decision made by min-P for B. For top-P, it’s important to have a sufficient accumulated mass. After removing C and D, just one A is enough.

## 9.2 Measuring the effects of decoding settings on model responses {#92}

| Change | Immediate effect | What to measure on the actual task |
| --- | --- | --- |
| Lower a positive temperature | The leader has more mass when there are fixed candidates. | Accuracy and variety of responses |
| Lower top-K or top-P | The available options are reduced when truncation is performed. | Whether required options disappear |
| Raise min-P | The cutoff rises relative to the leading token’s probability | Fraction of steps with only one candidate |
| Add a repetition penalty | Scores change for tokens that have already appeared | Unwanted repetitions and preservation of required fields |

The connectivity, truthfulness, and the proportion of correct labels are measured on the prepared answers. It’s not possible to extract the values of a single parameter from these answers.

---
