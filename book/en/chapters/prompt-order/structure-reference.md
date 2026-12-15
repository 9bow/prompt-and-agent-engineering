# Troubleshooting classification errors {#appendix-a_1}

| Element | What to specify | How to verify it |
| --- | --- | --- |
| Rule | Condition, priority and fallback | Two records with different expected labels |
| Input data | A separate block, type, and allowable values for the fields | Known, missing, and contradictory values |
| Response format | Object schema and field types | Validate the complete response |
| Examples | Records from both classes with reference answers | Evaluate on different records |
| Block placement | Fixed order within the message | Paired comparison with identical wording in a different order |

## Clarifying the classification rule in a prompt {#appendix-b}

| Original | Possible revision | What to check |
| --- | --- | --- |
| `This is a famous person` | `Famous person: YES` | Whether the source supports the field |
| `set to false if possible` | `If famous_person = YES, return false` | Whether the rule is mandatory |
| The rule and input share a paragraph | Two clearly labeled blocks | Does the proportion of correct labels change when these blocks are rearranged? |
| `It appears to be...` | `UNKNOWN` and the original quote | Whether uncertainty is preserved |
| One answer looked good | Error table for both classes | Number of examples in each class |

## Common mistakes in classification prompts {#13_1}

### How truncation can remove a classification rule {#131_1}

Let’s say that the request is composed of instructions, history, and product details. When the window is full, the application may discard part of the history or reject the request. Check the final input against the maximum length limit, including the service tokens and buffer space for responses.

### Resolving conflicting classification rules {#132_1}

The conditions “show all products available” and “hide products without a certificate” provide different solutions for products that are available but do not have a certificate. Specify the priority for this case, indicate the expected label for such cases, and include it in the tests.

### When a model treats a requirement as a preference {#133}

The phrase “hide the product if possible without a certificate” leaves room for exceptions. If there are no exceptions in this case, then write the exact condition: “Return `display = false` when `Certification = NONE`.” Also, specify the behavior in cases where the status is unknown.

In the instructions, it is possible for the developer to [make the opposite mistake](#agent-design-brief). “If there is no certificate, hide the product” defines the behavior of the program. “Add a certificate check to each screen” also specifies where to write the code. If the location for the check has not been selected yet, ask the agent to find a common rule for selecting products and determine which screens use this rule.

## Which decoding settings to compare after a classification error {#8-sampling}

Replacing the instructions and data in the prompt can change the initial scores of the following tokens (logics). At each step of the generation process, the decoder applies the selected settings to these scores. For example, it applies the temperature and the Top-K filter to these scores.

### How temperature affects label selection {#81-temperature}

Suppose each of the two labels corresponds to a single token. With a positive temperature `T` and a fixed set of candidates, lowering `T` increases the probability of the higher-scoring label. If the wrong label leads, a lower temperature can reinforce the error. At T = 0 the standard llama.cpp decoder selects the highest-scoring remaining candidate.

### How top-K and min-P constrain token selection in classification {#82-top-k-min-p}

The Top-K limit determines the number of candidates based on their rank. The Min-P threshold defines the threshold for the probability of being a leader. If a token is excluded, it will not be selected at this step. Even when both labels are possible after selection (e.g., `true` and `false`), their frequencies depend on the overall distribution and settings.

### What GBNF guarantees when a model selects a label {#83-gbnf-grammar}

In the task of moderating photographs, the GBNF grammar can only allow JSON objects with a logical field called `can_be_used` (“Can be published”). For grammars that accept both `true` and `false`, both values are equally valid in terms of form. Check the value according to the publication rules and the features of the photograph. For example, if `Famous person: YES`, then a value of `true` would violate the rule, even though the object passes the form check. Greedy is compatible with such restrictions. [Example using GBNF](#104-json-gbnf)

### Seeds and reproducibility in classification {#84-seed}

The seed determines the initial state of the generator that generates pseudo-random numbers. It doesn’t mean that the most likely token will be selected. For pairwise comparisons, use the same set of seeds in both cases. Keep track of the build, equipment, and startup parameters. In a pure argmax scenario, there is no random selection between different estimates.
