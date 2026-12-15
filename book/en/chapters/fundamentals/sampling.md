# Choosing the next token {#sampling}

[Logits](#logits) allow for comparing candidates based on their ranks. For random sampling, probabilities are needed. These probabilities can be calculated using [softmax](#softmax) after selecting the candidates.

## Greedy decoding and random sampling {#greedy-sampling}

A token is a fragment of text, such as a word, a part of a word, or a symbol. At each step, the model assigns numerical scores to possible continuations. The filter can exclude certain candidates. The decoder selects the next token from the remaining ones.

**Greedy decoding** selects the token with the highest overall score. When the scores remain unchanged, and there is only one leader, the choice is straightforward. In long texts, this mode can sometimes lead to repetitions.

In **random sampling**, the probability of selecting a particular token is determined by the distribution after applying the decoder’s settings. For example, if a token still has a 20% chance of being selected, then when this step is repeated on the same data, it will be selected on average once in five attempts.

!!! analogy "Everyday analogy"
    Suppose that there are still two dishes left in the menu. If the final probabilities are 0.8 and 0.2, then with a random selection, the second dish might sometimes end up on the table. With a greedy selection, you will get the first dish.

**Quick tour · 4/5** · [Find out why the JSON was cut short →](#11-temperature00-top_k1-grammar)

## How filters affect token selection {#sampling_1}

When choosing the next token, each filter operates only on candidates who have passed the previous filters. For example, if Top-K has already reduced the list to five tokens, the next Top-P will only select from these five tokens.

- **[Temperature](#21-temperature){.term-link}** - regulates the “contrast” of the distribution. It determines how sharply the leader separates itself from the rest of the group.
- **[Top-K](#22-top-k){.term-link}** - retains up to K tokens with the highest scores.
- **[Top-P](#23-top-p-nucleus-sampling){.term-link}** starts with the list having the lowest probability. This continues until the total mass reaches the threshold p (for example, 0.95).
- **[Min-P](#24-min-p){.term-link}** - removes tokens whose probability is too low compared to the leader.
- **[Repeat Penalty](#51-repeat-penalty){.term-link}** - Imposes a penalty on tokens that have already been encountered.

Next, you can [compare two orders of filters](#91), or [proceed to create the prompt](#task-acceptance).
