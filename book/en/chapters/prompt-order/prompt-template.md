# A prompt template for classification {#11_1}

In the experiment with prompts A through D, permission to publish a photo depended on a single fact. Did it show a famous person? The value of `Famous person` was known for every photo. Now the service requires five attributes. Some fields may be missing, and some may contain `UNKNOWN` instead of `YES` or `NO`. The service must distinguish three outcomes.

1. If at least one known feature requires prohibition, return `false`. The remaining fields will no longer affect the decision-making process.
2. If there are no known violations, but at least one mandatory feature is unknown, set the value to `null`. The application will pass the photograph and all relevant information to the moderator for manual review.
3. If all the required features are known, and none of them requires a prohibition, then return `true`.

Before running the template, update the response schema as well. In the [example with two inputs](#103-classification-gbnf-json-schema), the `can_be_used` field has a `boolean` type. Such a schema would prevent `null` values from being returned, even when the instruction requires manual validation.

```text
## TASK
Classify this record using only the supplied fields.
1. Return {"can_be_used":false} if any known blocking condition holds:
   Famous person = YES, Real photo = NO, Violence = YES,
   Nudity = YES, or Hate symbols = YES.
2. Otherwise return {"can_be_used":null} if any of those five fields
   is absent or has a value other than YES or NO (including UNKNOWN).
3. Otherwise return {"can_be_used":true}.
Person count and Face visible do not affect the decision.
Return only the JSON object.

## INPUT
Famous person: YES
Real photo: YES
Violence: UNKNOWN
Nudity: NO
Hate symbols: NO
```

Here, the value `{"can_be_used":false}` is expected. The feature `Famous person: YES` already requires a prohibition. The unknown value of `Violence` for this solution does not override this requirement.

For each row in the table, we only change the fields `Famous person` and `Violence` in the description of the photo. The field `Real photo` remains set to YES. The fields `Nudity` and `Hate symbols` remain set to NO. Let’s compare the expected solutions with the answers from [Qwen3.5-4B Q6_K](#prompt-order-reproduction) in a separate run. In `/completion`, we sent the block above without ending the line, along with the parameters for the control experiment and the scheme below.

| Famous person | Violence | According to the rule | Qwen |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | Row removed | `null` | **`true`** |
| NO | NO | `true` | `true` |

In the third experiment, we removed the `Violence` field from the photo description. The server returned valid JSON, but the model allowed publication. Without that field, we cannot tell whether anyone checked the photo for violence. The rules therefore require manual review (`null`). Only the fourth row explicitly states `Violence: NO`. Compare both the type and the value of `can_be_used` with the reference answer.

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

In the new schema, the key `can_be_used` is required in all responses. To send a value to the recipient, it’s necessary to send `{"can_be_used":null}`. An empty object `{}` or a string `"null"` as the value will not pass the validation check. Discuss with the recipient what should be done in case of any of the three allowed values.

**When the features have been identified**, the decision can be verified without using a model. The function first searches for sufficient grounds to impose a ban, and then checks the completeness of the data. If these steps are reversed, the first line of code will be incorrectly sent for manual verification.

**For practice purposes.** Save the function in `policy.py`. In the same directory, run the following command: `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"` The expected output is `None False`. This is a local test of the rules using two Python vocabularies. No server is required for this test.

```python
def decide(record):
    blocking = {"Famous person": "YES", "Real photo": "NO",
                "Violence": "YES", "Nudity": "YES", "Hate symbols": "YES"}
    if any(record.get(k) == v for k, v in blocking.items()):
        return False
    if any(record.get(k) not in ("YES", "NO") for k in blocking):
        return None
    return True
```

In JSON, the value of Python’s `None` will be converted to `null`. You should check the quality of extracting these features separately.

!!! analogy "Everyday analogy"
    The package clearly indicates that it contains prohibited items. Therefore, the shipment is rejected, even if the weight of these items isn’t recorded at all. If the items are allowed and the mandatory weight isn’t known, the package will first be weighed. The empty space in the box for the non-obligatory gift doesn’t prevent the package from being shipped.

## Adapting the template to your classification rules {#10_1}

<span id="102"></span><span id="104"></span>**Keep the meaning intact when extracting fields.** If the information is missing, keep `UNKNOWN`. The value `NO` indicates that the feature has been checked and it is indeed absent.

<span id="103-override-"></span><span id="105"></span>**Specify which attributes block publication.** Test each one in isolation. For example, set `Famous person: YES` and choose values for all other fields that allow publication. The expected decision is to block publication (`false`).

<span id="101"></span><span id="106"></span>**Check each change individually.** In the first comparison, move the entire block of data. If you want to check the position of a single field within that block, do so in a separate comparison.

<span id="107-chain-of-thought"></span>**Specify how to verify the basis for the model’s decision.** If you need an explanation, ask for the rule that blocks publication or a quote from the photo description (such as `Famous person: YES`). Check the quote against the exact text sent to the model. The schema above allows only `can_be_used`. To add `rule` or `evidence`, extend the schema and update the validator, or ask for an explanation in a separate request.
