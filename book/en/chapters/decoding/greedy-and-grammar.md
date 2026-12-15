# 11. How greedy decoding works with GBNF {#11-temperature00-top_k1-grammar}

The GBNF grammar defines the permissible form of the response. At each step, it only allows continuations that can continue the already given text, according to the rules of grammar. The diagram below can be interpreted on paper. To execute this, you need a [prepared request and a local server](#104-json-gbnf).

Let’s say that, according to the grammar, `code` can be either `red` or `blue`. The numerical score of a token before it is converted into a probability is called a logit. Suppose the highest logit value is for the token `green`. The grammar will exclude this token. A greedy algorithm will choose the token with the highest logit value among the allowed tokens.

```text
root ::= "{\"code\":\"" ("red" | "blue") "\"}"
```

Read the `root` rule from left to right. First, you need to type `{"code":"`, then choose `red` or `blue`, and finally add `"}`. The `|` symbol separates the options. The `\"` inside the rule indicates that the closing quote should be included in the output. So, the result would be `{"code":"blue"}`.

Within a line, eligibility is checked at each time a token is added, taking into account the already assigned symbols and tokenization processes. The probability of selecting a whole word may depend on several steps. Neither greedy selection nor ordinary random sampling examines the entire tree of possible responses.

```text
output so far: {"code":"
  ├─ g…  score 8 → ruled out by the grammar
  ├─ b…  score 6 → best allowed choice → continue with blue
  └─ r…  score 4 → allowed but scores lower
```

This is a conditional step, where each of the three candidates starts the word with the corresponding letter. For a completed JSON object, it’s still necessary to include the remainder of the value, the quotation marks, and the curly brackets.

In the [final request](#104-json-gbnf), this grammar works with `temperature = 0` and `top_k = 1`. To test this, reduce `n_predict` to 1. The limit may truncate the allowed prefix before closing the object, although every token that is issued is allowed.

In a reference run on the CPU (`llama-server`, commit `8642541`, `Qwen3.5-4B-Q6_K.gguf`), a limit of 32 tokens produced `{"code":"blue"}` with `stop_type = eos`. With a limit of 1 token, the same request produced just two characters, `{"`, with `stop_type = limit`. A single token can contain several characters.

**Quick tour · 5/5** · [Start the core course](#i) · [Return to the reading paths](#-)
