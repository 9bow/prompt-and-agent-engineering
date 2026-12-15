# Part 2. Decoding parameters in `llama.cpp` {#llamacpp}

For the calculations, it is sufficient to know that [logit](#logits) represents the score of a token before it is converted into a probability. The sum of these probabilities equals one. It is necessary to install `llama-server` and download the model file only for repeating the requests in [§10](#10).

Before selecting a token, the decoder can adjust scores and filter candidates. Follow [how it chooses a token](#3-greedy-vs-sampling), [how temperature and filters affect the choice](#21-temperature), [why text repeats](#51-repeat-penalty) and [what stops generation](#6). The [JSON example](#11-temperature00-top_k1-grammar) shows how a valid prefix can end abruptly before the closing brace. To compare settings, use a [paired evaluation](#133-ab).

The default values in the reference guide have been verified against the source code of llama.cpp using the command `7de1119`. In the [experiment with the prompt order](#2), the actual version of the server with the ID `8642541` is described. To compare the build results, compare the default values obtained from the `llama-server --help` command with the parameters you specified when running the server.
