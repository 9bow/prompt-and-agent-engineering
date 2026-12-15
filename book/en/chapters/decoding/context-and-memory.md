# 8. Context length and memory use {#8}

## 8.1 Setting the context window in llama.cpp {#81}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `n_ctx` | int | Context window in tokens |

In llama.cpp, `--ctx-size` sets the context window in tokens. With a value of 0, the common CLI uses the model’s configured size. On a server, check the actual allocation per sequence as well. If a sequence outgrows its window, the server may reject the request, stop generation or shift the window by dropping earlier context. Leave room for new tokens.

## 8.2 Extending the context window with RoPE scaling {#82-rope-scaling}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `rope_freq_base` | float | Base [RoPE](#7-positional-encoding) frequency{.term-link} |
| `rope_freq_scale` | float | Frequency scaling factor |

RoPE scaling changes the way tokens are encoded. In some models, a specific scaling method has already been used during training. In other models, it is applied during runtime to handle sequences that are longer than those used during training. Increasing the available window size does not necessarily improve the quality of results. Check whether the specific facts are extracted from the beginning, middle, and end of the long input.

!!! analogy "Everyday analogy"
    By reducing the scale of the map, you can fit the entire route on a single page. Check that the necessary turns are still visible. The capacity and visibility of various elements are measured separately.

---
