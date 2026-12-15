# Part 1 recap {#_1}

If the answer is incorrect, determine exactly what the model saw. The question regarding self-pulling might have received an incorrect answer due to outdated documentation, loss of important information during context collection, or errors during generation. Compare the date of the documentation with the current conditions for self-pulling. Find the relevant section in the request that the model received. Then, compare this section with its response.

In the [second part](#llamacpp), it can be seen how the model chooses the next continuation. Even when the input is the same, it’s important to consider which continuations are allowed, how the next token is chosen, and at what point the response stops.

---
