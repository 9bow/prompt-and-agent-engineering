# Part 1 recap {#_1}

When an answer is wrong, reconstruct what the model saw. Take the question about how long a store holds an order for pickup. The policy may be out of date, the application may have dropped the relevant passage while assembling the prompt, or the model may have misread it. Check the document date against the current policy. Locate the passage in the actual request. Then compare it with the answer.

In the [second part](#llamacpp), it can be seen how the model chooses the next continuation. Even when the input is the same, you should consider which continuations are allowed, how the next token is chosen, and at what point the response stops.

---
