# 13. Practical advice on tuning text generation {#13}

## 13.1 Choosing a baseline for an experiment {#131}

Start by providing recommendations for your model. [Select the default mode for the task](#12-summary) and save its settings. For comparison purposes, change one parameter at a time, and always send the same requests to the models.

## 13.2 Finding the cause of an incorrect response {#132}

| Symptom | What to check first | How to test a possible cause |
| --- | --- | --- |
| A phrase or an entire paragraph repeats | Does the sentence repeat itself in the prompt itself, or in the examples of responses? Is the message template suitable for the selected model? | Compare the model’s responses before and after changing one penalty for repetitions. Check whether the necessary repetitions are still retained. |
| The text loses coherence | Template, input data, quantization, and sampling settings | First, obtain an answer using a short example with the recommended template. Then, change the temperature. |
| Truncated JSON | The reasons for termination, the limit on the number of response tokens, and obtaining all parts of the stream | Save the model text before it is processed by the application, as well as the reason for the stoppage of the generation process. Check whether the entire text is interpreted as JSON. |
| The response field is empty | Does the field in the original document have any meaning? And does the schema allow for an empty string to be entered? | Provide two documents with one difference: for example, in the first document, there is an order number, while in the second document, this number is omitted. Compare the values of the fields in the responses. |
| The model appears to have forgotten a fact | Has the desired fragment been included in the request to the model after selecting the documents and trimming the text? | Move the same fact closer to the question, while keeping the limit intact. If it no longer exists at the input level, correct the build of the context. |
| The responses are identical | Greedy mode, fixed seed, number of acceptable candidates | Compare the allowed options and parameters for execution before making any changes to the model. |

## 13.3 Comparing generation settings on the same inputs {#133-ab}

1. Prepare the [set of tools for configuration and individual testing](#eval-paired-holdout). Include rare cases with high error rates (for example, reviews containing personal data, which cannot be published).
2. Compare configurations A and B on the same set of requests to the model. For example, compare them based on a set of reviews with known solutions provided by the moderators. Change one parameter, such as the temperature. Keep the version of the model, the runtime, and all other settings unchanged.
3. To evaluate the variability in a random sampling, use the same set of `seed` for both configurations in every request. For example, 40 independently selected reviews and three values of `seed` will result in 120 runs for each configuration. The number of different reviews remains the same, which is 40.
4. For each request, compare the responses of the model when the settings are set to A and B, in terms of correctness, format, and length. For repeated requests for the same request, assess how much the responses change. Test the selected settings on delayed requests that were not used during the selection process.

---
