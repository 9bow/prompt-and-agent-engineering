# 14. What to check after tuning the decoder {#14}

1. For a machine-readable response, provide the [schema or grammar](#42-json-schema). Identify the cause of the failure and analyze the object involved.
2. For classification purposes, start with the basic configuration. Then, compare the labels of the model with those of the pre-marked answers (e.g., the decisions made by the moderators). Greedy is allowed both with and without structural constraints.
3. When setting up filters, keep in mind the [order of the steps](#12-sampler-chain). Changing the temperature before and after top-P can result in different sets of candidates.
4. To compare the settings for decoding, save a version of the model, a version of the execution program, and the complete request with all the parameters for generation. In case of random sampling, repeat the tests on identical sets of seeds.

In the [third part](#llm), we leave the settings for decoding unchanged, and move the blocks of the prompt. What will happen to the selected label? Details regarding individual parameters are provided in [Appendix A](#appendix-a).
