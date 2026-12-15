# Training and adapting a model {#iii}

For the first reading, it’s sufficient to understand [what problem the model is learning to solve](#pretraining-next-token) and [how the instructions change its responses as examples](#21-instruction-tuning-instruction-following). Then, move on to [defining your own problem](#task-acceptance). The methods for setting up and adapting the model are useful when choosing a model or during further training.

## How a model learns to predict the next token {#pretraining-next-token}

In autoregressive **pretraining**, the model learns to continue text. The text itself supplies the target tokens. This way of deriving training examples from the data is called *self-supervised learning*. Suppose “Snow falls tonight” splits into exactly three tokens. To compute the loss, we use the first two tokens (“Snow”, “falls”) as **inputs** and the next tokens (“falls”, “tonight”) as **targets**. The probabilities in the table are illustrative.

| Visible prefix | Actual next token | Probability assigned to it | Loss in bits |
| --- | --- | --- | --- |
| Snow | falls | 1/2 | −log₂(1/2) = 1 |
| Snow falls | tonight | 1/8 | −log₂(1/8) = 3 |

During training on “Snow falls tonight”, the model might prefer “melts” after “Snow”. When it predicts the third word, it still gets the actual prefix “Snow falls”. This is *teacher forcing*. A causal mask lets us compute both positions in one pass while keeping each position from seeing the next token.

With a single target token at each position in the training text, the loss at that position is `−log p`, where `p` is the probability assigned to the target token. The smaller the probability, the larger the loss. This is cross-entropy with a one-hot target, also known as negative log-likelihood (NLL).

**How does loss drive learning?** Model weights are adjustable numbers, such as the coefficients that transform an input vector into a query Q. The gradient tells us how small changes in those numbers would affect the loss. The optimizer uses the gradient to calculate weight updates intended to reduce the loss.

It helps to distinguish two meanings of “weight”. The coefficients used to compute Q are stored in the trained model. The model computes attention weights, such as 3/4 and 1/4 in §8, afresh for each input.

**From loss to [perplexity](#12-perplexity).** Using base-2 logarithms, the average loss in the table is `(1 + 3) / 2 = 2` bits. Raising 2 to this power gives 4. With natural logarithms, the average loss is `ln 4` nats. The inverse operation gives the same value, `exp(ln 4) = 4`. [Causal language modeling](https://huggingface.co/docs/transformers/tasks/language_modeling) and [perplexity](https://huggingface.co/docs/transformers/perplexity)

**What changes during SFT and generation?** Supervised fine-tuning can use instruction and reference answer pairs. For example, the target answer to “Name the precipitation in ‘Snow falls tonight’” is “snow”. In answer-only training the question supplies context and only answer tokens contribute to the loss. In ordinary inference there is no reference answer or weight update. The decoder selects a new token, which becomes part of the next prefix. [SFT modes](https://huggingface.co/docs/trl/sft_trainer)

```text
position        1                   2
input           Snow                falls
visible prefix  Snow                Snow falls
target in text  falls               tonight
loss            −log₂ P(falls)      −log₂ P(tonight)   (given each prefix)
```

!!! analogy "Everyday analogy"
    **Predicting a covered line of text.** A student sees “Snow” and divides a bet among possible continuations. The teacher reveals the actual word “falls”. The smaller the bet on that word, the greater the loss. The student places the next bet after seeing “Snow falls”. Later, when writing a story independently, the student must continue from the words they wrote themselves.

---

## 21. Teaching a model to follow instructions (instruction tuning) {#21-instruction-tuning-instruction-following}

The base model has been trained to continue the text. The request can receive a response, the continuation of a list of questions, or some other plausible fragment of text. **Instruction Tuning** is an additional training process, after which the model learns to follow instructions.

**Connection to prompt engineering:** For models that are configured for dialogues, reproduce the message format used during their training. [How to apply the chat template](#30-prompt-template-chat-template)

---

## 22. Learning from human preferences (RLHF, DPO, and PPO) {#22-rlhf-dpo-ppo}

Let’s say that there are two answers for one question. The appraiser preferred the answer that accurately conveyed the conditions for returning the product. Such a pair of answers can be used in various ways.

- In classic **RLHF**, human preferences between pairs of responses provide the training data for a reward model. It scores new responses. A reinforcement learning algorithm such as **PPO** uses those scores to update the model that generates the responses.
- **DPO directly changes the relative preference given to the selected answer, compared to the rejected answers, taking into account the reference model.** For this purpose, it’s sufficient to have well-defined pairs of options. A separate reward model and the step of generating new answers through the RL loop are not required. [Work on DPO](https://arxiv.org/abs/2305.18290)

!!! analogy "Everyday analogy"
    According to the evaluations of the tasters, a judge can be trained to assign scores to new dishes. Another option is to show the chef a pair of recipes immediately, and then see which of the two recipes was preferred each time. Both procedures depend on what exactly the tasters valued.

Setting the preferences affects the typical responses and failures. However, a specific request may still lead to an error.

---

## 23. Fine-tuning and adapters (LoRA and QLoRA) {#23-fine-tuning-lora-qlora}

**Fine-Tuning** - Additional training of the model using specialized data.

- **Full Fine-Tuning** updates all the weights of the base model. Memory is required for storing the weights, gradients, state of the optimizer, and intermediate calculations. A small model can be further trained on a single device. For larger models, the number of devices required depends on their size, accuracy, the length of the examples, and the available memory.
- **LoRA (Low-Rank Adaptation)** teaches low-rank matrices how to make corrections to the selected layers, while keeping the frozen base weights unchanged. The size of the adapter depends on the rank, the number of layers, and the dimensions of the matrices.
- **QLoRA** trains adaptors based on frozen quantized weights. The authors demonstrated that it is possible to train an adaptor for a model with 65 billion parameters, using just one GPU and 48 GB of memory. The requirements also depend on the length of the sequence and the size of the batch. [Dettmers et al., QLoRA](https://arxiv.org/abs/2305.14314)

In the linear layer with the LoRA adaptor, the input `x` has two paths. The base matrix `W` is frozen. The matrices `A` and `B` are trained. For simplicity, we assume that the correction factor is equal to 1. If the individual adaptor is disabled, only the upper path remains.

```{.text .ascii-diagram role="img" aria-label="One branch applies the frozen matrix W to the input. The other applies A and then B. The two branches are added at the output."}
         +--> W (frozen) ------> W x ------+
         |                                 |
Input x -+                                 +--> (+) --> output
         |                                 |
         +--> A --> B ---------> B (A x) --+
          trainable matrices
```

**How many numbers need to be trained?** Let’s assume that the layer receives and outputs a vector of 100 numbers. Then, in `W`, there are `100 × 100 = 10 000` coefficients stored. At the lower level, the matrix `A` converts these 100 numbers into 4 numbers, and matrix `B` converts these 4 numbers back into 100 numbers. As a result, the correction can be added to the output of the upper level.

In this example, the adapter has only `100 × 4 + 4 × 100 = 800` training coefficients. The intermediate size of 4 limits the rank of the correction factor. All of the 10,000 base coefficients are still needed for calculating the response. However, during the training process for the adapter, these coefficients remain unchanged.

!!! analogy "Everyday analogy"
    Imagine that a transparent layer has been applied to the paper map of the city, with temporary detours indicated on it. The route to the train station has changed, although nothing has been erased from the map itself. An outdated detour can even prolong the journey. Similarly, a separate LoRA adaptor can worsen the results of a problem where the underlying weights remain unchanged.

Before further training the model, prepare the test questions and expected responses. If the model lacks relevant data, provide it with the necessary information (e.g., current return policies). If the response does not follow the required format, clarify the instructions and show an example of a correct response. When the model repeatedly makes the same error on the test data, it’s possible to assess whether further training is needed. The instructions and examples in the test questions are useful even after the model has been adapted.

---

## 24. Weight quantization, GGUF, GPTQ, AWQ, and EXL2 {#24-quantization-gguf-gptq-awq-exl2}

Quantization reduces the numerical precision of model weights to save memory and potentially speed up inference.

| Format or method | Purpose |
| --- | --- |
| GGUF | Container for weights and metadata. It can store tensors of various types, including F16 and quantized tensors. |
| GPTQ | Uses layer inputs from calibration examples to estimate how rounding weights affects the layer’s output. After rounding a weight, it adjusts remaining weights to reduce the error. |
| AWQ | Uses activation statistics to identify channels that are particularly sensitive to rounding errors and chooses channel scales before quantization. |
| EXL2 | Format: ExLlamaV2. For different parts of the model, you can choose different bit depths and specify the average number of bits per weight. |

**What is activation?** It refers to the values that a layer receives or calculates when processing a specific input. For example, in several examples, one of the input numbers often turns out to be larger than expected. When this number is multiplied by the weight, even a small rounding error can significantly affect the result. Both GPTQ and AWQ use examples of inputs. The distinctive feature of AWQ is that it determines the appropriate scale for individual components of the input vector.

The notations Q8, Q5, or Q4 describe families of algorithms with varying levels of precision. The actual size and speed also depend on various operational coefficients, the combination of tensor types, and the support provided by the computational cores.

!!! analogy "Everyday analogy"
    If the dimensions of the boards are stored with rounding to the nearest centimeter, the documentation becomes simpler. For a shelf, such precision may be sufficient. However, the joint between two components won’t be perfectly aligned. Check the specific task for which the measurements are required.

Compare the original version with the quantized version on some examples. This is especially important for the code and tasks that require precise values. Also, measure the memory usage and latency on the target hardware.

---

## 25. Knowledge distillation {#25-distillation}

During distillation, the “learner” learns to replicate the behavior of the teacher’s model. In the classical approach, the signal is represented by the distribution of probabilities associated with the teacher’s responses. During distillation at the sequence level, the learner learns from the responses generated by the teacher. For the second approach, a pair of “request-response” interactions is sufficient. [Kim and Rush, Sequence-Level Knowledge Distillation](https://aclanthology.org/D16-1139/)

!!! analogy "Everyday analogy"
    Suppose the teacher picks answer A. From that letter alone, the student cannot tell how close B came to winning. The distributions 51% and 49%, or 99% and 1%, have the same winner but assign very different probabilities to the alternative.

---

## 26. Mixture of experts (MoE) {#26-mixture-of-experts-moe}

The architecture in which the model consists of several “experts” (subnets), but only a few of them are activated for each token. This allows for a huge number of parameters to be used, while maintaining moderate computational costs.

!!! analogy "Everyday analogy"
    Imagine a large hospital with dozens of specialists. When a patient arrives, they are referred to 2 or 3 doctors who are actually needed for that particular case, rather than all the doctors in the hospital. The overall expertise of the hospital is impressive, but each individual case is handled by a small team of experts.

In Mixtral, the 8×7B router for each MoE layer selects two experts from the eight experts available for each token. The overall layers also participate in the calculations. The number of active parameters, the memory required to store all weights, and the actual latency are different metrics. [Description of Mixtral architecture](https://arxiv.org/abs/2401.04088)

---

## 27. Catastrophic forgetting during fine-tuning {#27-catastrophic-forgetting}

The problem is that a model trained on new data **forgets** what it learned in the past. This becomes critical during [Fine-Tuning](#23-fine-tuning-lora-qlora){.term-link}.

**What changes with [LoRA](#23-fine-tuning-lora-qlora)?** The base weights remain fixed during the training of the adapter. When the adapter is enabled, it affects the results of the layer calculations. As a result, the previous skills may deteriorate. If the adapter is stored separately and the base model remains unchanged, it can be disabled, allowing us to return to the original model. [What were the results of the experiments with LoRA](https://arxiv.org/abs/2405.09673)?

Compare the responses of the same model with and without the LoRA adaptor, across two validating sets. One set tests the new task of classifying orders, while the other set tests the existing skill in extracting the order number. If the performance worsens, add more examples of the existing task to the training data, and repeat the comparison using the same sets. For the [final evaluation](#eval-paired-holdout), separate the examples of both tasks.

---

## 28. Overfitting and underfitting {#28-overfitting-underfitting}

- **Overfitting (overfitting).** The model performs well on training examples, but it performs significantly worse on new examples from the same distribution.
- **Underfitting (poor training).** The model fails to learn the patterns effectively, and it makes mistakes even when dealing with training examples.

!!! analogy "Everyday analogy"
    In the trial exam, the student recognizes the learned formulas and equations, but they lose their ability to apply them when they need to rephrase them. This gap between familiar and new problems is similar to a situation where one is retraining for a new task. If even the familiar problems are difficult to solve, then it’s necessary to check whether the student has fully mastered the material.

**How to distinguish between retraining and data changes.** Suppose, after [pre-training](#23-fine-tuning-lora-qlora), the model starts to make errors in the Russian-based requests. First, test it on an independent sample of similar requests with the same settings. A significant difference from the results after training suggests that there may be a problem with retraining. If everything is fine on this sample, but the errors are concentrated in the long bilingual requests, then check how the language and length of requests have changed for real users. Both reasons could be at work at the same time. [Conditions for comparing samples](https://developers.google.com/machine-learning/crash-course/overfitting/overfitting)

---

## 29. Comparing models on benchmarks such as MMLU, HumanEval, and GSM8K {#29-benchmark-mmlu-humaneval-gsm8k}

Standardized tests of model capabilities

| Benchmark | What it measures |
| --- | --- |
| MMLU | Knowledge across 57 subjects, from physics to law |
| HumanEval | Python code generation |
| GSM8K | School math word problems |
| HellaSwag | Common sense |
| ARC | Scientific reasoning |
| TruthfulQA | Resistance to hallucinations |

**For the prompt engineer:** Benchmarks show the “average” performance of the model, but they don’t tell us how well the model will perform on *your* specific task. A model with a higher MMLU score may have worse performance when generating JSON output. Always test the model using your own data.

**Modern benchmarks (2024–2025):**

| Benchmark | What it measures |
| --- | --- |
| GPQA | Questions related to graduate studies in physics, chemistry, and biology |
| MATH / AMC | Complex mathematical problems (olympiad-level) |
| SWE-bench | Fixing real bugs in the GitHub repositories |
| LiveBench | It updates the tasks to reduce the risk of conflicts with the training data. |
| Chatbot Arena | It collects pairs of participants’ preferences regarding their responses to their queries. |
| IFEval | The accuracy of following instructions |
| BigCodeBench | Generating code that uses libraries and APIs |

**Benchmark saturation.** If almost all candidates solve 99 out of 100 tasks, then the final scores are not very useful for selecting a model. Look at which tasks the models make mistakes, and add more complex examples from your own service. There is no universal threshold for saturation at 90%. It’s important to consider the size of the sample, the variability of results, and any significant differences that are relevant to your task.

**Data contamination.** A familiar problem in training can lead to overestimating a person’s ability to solve new problems. Fresh tasks reduce this risk. In Arena, users can ask both familiar and unfamiliar questions. For your system, keep a separate sample for testing, and monitor the intersections with the data settings. [LiveBench](https://arxiv.org/abs/2406.19314), [Chatbot Arena](https://arxiv.org/abs/2403.04132)

---

## 29a. How training data affects model behavior {#29a-training-data data-toc-label="29a. Training data"}

Training data affects the languages, facts, methods of solution, and assumptions that the model tends to reproduce more often. The architecture, training objectives, preferences, available context, and decoding also influence the specific responses produced by the model.

**Key concepts:**

- **Knowledge cutoff** refers to the declared time limit for knowledge regarding training. It does not guarantee completeness of information regarding events that occurred earlier. Up-to-date information can be obtained through requests or from external sources.
- **Tokenization cost** - additional costs associated with breaking up comparable text using a specific tokenizer. Compare the number of tokens in the same messages during translation. The result depends on the language, the corpus, and the tokenizer used. The token count itself does not measure the quality of the response.
- **Data contamination** - The inclusion of test examples from the [benchmark](#29-benchmark-mmlu-humaneval-gsm8k) in the training data. Such overlap can inflate the score for the model’s ability to solve new problems. A single occurrence of such a discrepancy cannot be used to determine whether the model remembers the correct answer.
- **Bias in data** - If the training data contains more texts with certain political opinions, cultural contexts, or styles, then the model will replicate these patterns. This isn’t an “opinion” of the model - it’s a statistical reflection of the training data.

**For the prompt engineer:**

- Compare the options for the “prompt” in different programming languages for the same tasks. Record the input length, errors, and costs.
- If the answer depends on up-to-date data, please submit the document along with the date of publication (e.g., a new price list). Then, check the response based on that information. One mistake is not enough to determine whether the fact has been encountered during training.

An increase in the size of the dataset does not in itself confirm the truth of a particular answer. For facts that are important to the user, it’s necessary to link the answer to an accessible source of information, and to verify whether that source actually supports the conclusion reached. [ reliance on sources for verification](#39-grounding)

---
