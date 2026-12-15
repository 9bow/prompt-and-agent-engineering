# 分类任务参考示例 {#9_1}

## 示例一 评论情感与发布规则 {#1_1}

假设有一条英文评论“Damn good! I’ll be back tomorrow!”（太好吃了！明天我还来！）。咖啡馆老板想知道顾客是否喜欢这里的食物，审核员则要判断这条评论能否直接发布。在这个例子中，编辑把英文单词“damn”列入了需要复核的词表。

!!! analogy "生活中的类比"
    在报纸上有一条规定：包含个人电话号码的信件会被保留下来，直到该号码被删除为止。读者会对编辑部表示感谢，并留下自己的电话号码。当该号码被删除后，信件就可以被刊登了。此时，信件的积极态度仍然保持不变。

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

在初步评审中，我们期望得到这样的响应：

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

把原文中的“Damn good”替换为“Very good”，重新发送请求。预期回答如下。

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

两条评论都表明顾客喜欢这里的食物。变化的只有是否出现“damn”以及评论能否直接发布。要验证提示词顺序的影响，分别针对两条评论交换 RULES 和 INPUT 的位置，保持文本不变。分开比较情感分类、是否命中待复核词和发布决定。

---

## 示例二 筛选商品 {#2_1}

**任务：** 假设模型负责决定是否在网站上展示该产品。根据网站的规定，如果没有相关证书的产品，即使其他条件都满足，也应该被隐藏起来。

**产品描述**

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

根据规定，必须隐藏该产品的信息。虽然产品的评分很高，但如果没有相关的证书的话，那就无法弥补这一点了。

**规则列表**

在这个例子中，应用已经检查过 `Certification` 和 `In stock` 两个字段，确保它们的值有效。对于缺少必填字段或字段值未知的商品卡片，应用在调用模型之前就会转交人工审核。否则，`Otherwise` 这一分支可能错误地允许展示这些卡片。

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

在第二个提示词中，增加了一个关于产品是否有库存的条件，同时删除了产品的描述。这是修改需求的一个例子。为了试验两种提示词中项目的顺序，请保留与认证和库存相关的条件，以及产品卡片中的所有字段。

---

## 示例三 在自提点验收商品 {#3}

假设交货点只接受密封良好的箱子。应用会接收每个箱子的检查结果。虽然卖家的评分很高，但这并不能替代正式的检验过程。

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

预期结果为 `INSPECT`。第二个版本把 INPUT 移到 RULES 之前，字段和措辞保持不变。再用 `BROKEN` 和 `INTACT` 分别测试两个版本，对应的参考答案为 `HOLD` 和 `ACCEPT`。封条状态一旦有了结构化的字段，用普通代码处理这三种情况成本更低，也更容易测试。模型可以用在上一步，从自由格式的验收报告中提取封条状态。

---
