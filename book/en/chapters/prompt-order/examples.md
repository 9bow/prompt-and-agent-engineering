# Classification examples for reference {#9_1}

## Example 1. Review sentiment and the publication rule {#1_1}

Consider two tasks involving the review “Damn good! I’ll be back tomorrow!” The café owner wants to know whether the guest enjoyed the food. The moderator needs to decide whether to publish the review immediately. In this example, the editor has put “damn” on the list of words that require review.

!!! analogy "Everyday analogy"
    In newspapers, there’s a rule: letters with personal phone numbers are kept until the number is removed. The reader expresses gratitude to the editorial staff and leaves their phone number behind. When the number is removed, the letter can be published. The positive tone of the letter remains unchanged in this case.

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn good! I’ll be back tomorrow!
```

For the initial review, we expect this response:

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

Replace “Damn good” with “Very good” and repeat the request. Expect the following response.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

In both reviews, the guest enjoyed the food. Only the presence of “damn” and the publication decision changed. To test the effect of prompt order, swap RULES and INPUT for each review without changing the text. Compare the sentiment, the flagged word and the publication decision separately.

---

## Example 2. Filtering products {#2_1}

**Task:** Suppose the model decides whether to display the product on the website or not. According to the website’s rules, the product without a certificate should be hidden, even if all other conditions are met.

**Product description**

```
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
Description: Premium quality, hand-picked...

Task: Decide if this product should be displayed.
Rule: Products without certification must NOT be displayed.
```

According to the terms of the agreement, it is expected that the display will be prohibited. A high rating does not override the absence of a certification.

**List of rules**

Here, the application has already checked that `Certification` and `In stock` are filled with valid values. Cards that lack any required fields or have unknown fields are sent for manual verification before the model is called. Otherwise, the `Otherwise` branch might incorrectly allow the display of those cards.

```
## DISPLAY RULES (apply strictly)
1. Certification = NONE → display = FALSE (absolute, no exceptions)
2. In stock = NO → display = FALSE
3. Otherwise → display = TRUE

## PRODUCT DATA
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
```

In the second prompt, a condition regarding the availability of the product in stock was added, while the description of the product was removed. This is an example of how requirements can be edited. For experimentation with the order of items in both prompts, keep the conditions related to the certification and availability in stock, as well as all the fields of the product card.

---

## Example 3. Accepting an item at a pickup point {#3}

Let’s assume that the delivery point only accepts boxes with a solid seal. The application receives the results of the inspection for each individual field. A high score from the seller does not replace the inspection process.

```text
## RULES
Seal = BROKEN → HOLD
Seal = INTACT → ACCEPT
Seal missing or UNKNOWN → INSPECT

## INPUT
Product: Electric kettle
Seller rating: 4.9
Seal: UNKNOWN
```

Expect `INSPECT`. For the second version, move INPUT before RULES without changing the fields or wording. Run both versions with `BROKEN` and `INTACT` as well. The reference answers are `HOLD` and `ACCEPT`, respectively. Once the field is structured, ordinary code can handle these three branches more cheaply and is easier to test. A model may help earlier, when extracting the condition from a free-form inspection report.

---
