# 8. Context length and memory use {#8}

## 8.1 Setting the context window in llama.cpp {#81}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `n_ctx` | int | Context window in tokens |

The `--ctx-size` parameter determines the size of llama.cpp context window in tokens. When the value is 0, the general CLI takes the size from the model. On the server side, you can also see the actual context of a single sequence. If there’s an overflow, it may lead to request failures, halted generation, or the window being moved (freeing up space for earlier contexts). Make sure to reserve space for new tokens in advance.

## 8.2 Extending the context window with RoPE scaling {#82-rope-scaling}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `rope_freq_base` | float | Base [RoPE](#7-positional-encoding) frequency{.term-link} |
| `rope_freq_scale` | float | Frequency scaling factor |

RoPE scaling changes the way tokens are encoded. In some models, a specific scaling method has already been used during training. In other models, it is applied during runtime to handle sequences that are longer than those used during training. Increasing the available window size does not necessarily improve the quality of results. Check whether the specific facts are extracted from the beginning, middle, and end of the long input.

!!! analogy "Everyday analogy"
    By reducing the scale of the map, it’s possible to fit the entire route on a single page. Check that the necessary turns are still visible. The capacity and visibility of various elements are measured separately.

---
