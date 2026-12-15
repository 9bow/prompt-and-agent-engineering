# 3. Greedy decoding and random sampling in llama.cpp {#3-greedy-vs-sampling}

## Enabling greedy decoding {#greedy}

In the standard llama.cpp sampler chain, set `temperature = 0` for greedy decoding. The decoder chooses the highest-scoring token **among the candidates that reach the temperature step**.

There’s also an earlier point of selection. When `top_k = 1`, only one candidate remains at the top-K stage. With all other settings set to their default values, both methods yield the same result for the single leader. If we enable the selection based on typicality or XTC between top-K and temperature, these filters may eliminate the original leader, as long as there are several candidates. In §9.1, we will discuss such a scenario in detail.

!!! analogy "Everyday analogy"
    The navigator at each intersection chooses the shortest next path. This sequence of decisions can lead to a long detour. Thus, the best token at the current step does not guarantee a successful outcome overall.

### When greedy decoding helps {#_6}

- The greedy selection can be used as a basic mode for comparing two prompts.
- If the scores are fixed, then all stages up to the greedy selection are determined by certain rules, and there is only one leader. The result does not depend on the `seed` - the initial value of the random number generator.

### Limitations of greedy decoding {#_7}

- Greedy decoding can repeat an awkward phrase or select an incorrect label.
- If, under the same request, greedy decoding gives different answers, find the first position where the tokens differ. Compare the versions of the program that are used to run the model and the scores of the tokens at this position. Did the two tokens share the first position?
- In [GBNF](#4-grammar-gbnf), the choice is limited by the grammar rules. For example, if the grammar allows two labels, check the original data to see whether the model has chosen the correct label.

### How the seed affects reproducibility {#seed}

| Parameter | Type | Default value |
| --- | --- | --- |
| `seed` | int | -1 (random) |

The `seed` initializes the pseudorandom number generator used for sampling. To reproduce a run, also record the model, chat template, llama.cpp build, device type and batching parameters. Pure argmax makes no random draw.

!!! analogy "Everyday analogy"
    In the card program, there’s a number associated with each distribution. If we start with the same deck and shuffle it using the same algorithm, with the number 42 as part of the shuffling process, then the distribution can be repeated. In another program, the number 42 doesn’t tell us anything about the order of the cards. The seed value also makes sense when combined with the conditions for running the program.

The version of `llama.cpp`, the computing platform used (CPU, CUDA, Metal), and the size of the battle can affect the reproducibility of the results, even when using just one `seed`.

---
