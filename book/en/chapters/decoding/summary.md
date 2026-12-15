# 12. Choosing an initial decoding strategy {#12-summary}

| Desired result | Where to start | What to verify |
| --- | --- | --- |
| A label for one object (for example, whether a review can be published). | [Greedy decoding](#102-classification-extraction-grammar) | Agreement with the moderator’s decision and behavior when there is a lack of data |
| A JSON object for software to process | [Schema-constrained generation](#103-classification-gbnf-json-schema) | Was it possible to fully understand the entire response? Are the types of fields correct? And do the values match those in the original data? |
| Several alternative phrasings | [Sampling at a positive temperature](#101-chat-general) | Variety without changing the meaning |
| Long text with repeated passages | [Checking the repetition penalty](#51-repeat-penalty) | Have the unwanted repetitions disappeared, and have the repeated names and terms been preserved? |

The various settings for specific requests are compiled in the [reference configurations](#10). In case of a failure, please refer to the [symptom table](#132).
