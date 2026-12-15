# 3. Greedy decoding and random sampling in llama.cpp {#3-greedy-vs-sampling}

## Enabling greedy decoding {#greedy}

In a normal chain of calls to llama.cpp, set `temperature = 0` for greedy selection. The decoder will pick the token with the highest score **among those that have reached the temperature stage**.

There’s also an earlier point of selection. When `top_k = 1`, only one candidate remains at the top-K stage. With all other settings set to their default values, both methods yield the same result for the single leader. If we enable the selection based on typicality or XTC between top-K and temperature, these filters may eliminate the original leader, as long as there are several candidates. In §9.1, we will discuss such a scenario in detail.

!!! analogy "Everyday analogy"
    The navigator at each intersection chooses the shortest next path. This sequence of decisions can lead to a long detour. Thus, the best token at the current step does not guarantee a successful outcome overall.

### When greedy decoding helps {#_6}

- The greedy selection can be used as a basic mode for comparing two prompts.
- If the scores are fixed, then all stages up to the greedy selection are determined by certain rules, and there is only one leader. The result does not depend on the `seed` - the initial value of the random number generator.

### Limitations of greedy decoding {#_7}

- When making a hasty choice, the model may repeat an unsuccessful phrase or select the wrong label.
- If, under the same request, the greedy algorithm gives different answers, find the first position where the tokens differ. Compare the versions of the program that are used to run the model and the scores of the tokens at this position. Did the two tokens share the first position?
- In [GBNF](#4-grammar-gbnf), the choice is limited by the grammar rules. For example, if the grammar allows two labels, check the original data to see whether the model has chosen the correct label.

### How the seed affects reproducibility {#seed}

| Parameter | Type | Default value |
| --- | --- | --- |
| `seed` | int | -1 (random) |

In random sampling, the `seed` determines the initial state of the generator that generates pseudo-random numbers. To replicate the experiment, it is important to keep a copy of the model, the message templates, the build of llama.cpp, the device type, and the parameters for the batch processing. In the case of pure argmax, random sampling is not used.

!!! analogy "Everyday analogy"
    In the card program, there’s a number associated with each distribution. If we start with the same deck and shuffle it using the same algorithm, with the number 42 as part of the shuffling process, then the distribution can be repeated. In another program, the number 42 doesn’t tell us anything about the order of the cards. The seed value also makes sense when combined with the conditions for running the program.

The version of `llama.cpp`, the computing platform used (CPU, CUDA, Metal), and the size of the battle can affect the reproducibility of the results, even when using just one `seed`.

---
