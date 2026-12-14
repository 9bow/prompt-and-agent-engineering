# 分类示例 {#9_1}

## 示例 1　评论情感与发布规则 {#1_1}

“Damn delicious! I’ll be back tomorrow.”（太好吃了！我明天还来。）咖啡馆老板想知道顾客是否喜欢这里的食物，审核员则需要判断这条评论能否立即发布。本例中，编辑将英文单词“damn”列入了需要审核的词表。

!!! analogy "生活中的例子"
    一家报社另有规定，来信中的私人电话号码要删掉后才能刊登。有位读者写信感谢编辑部，并留下了电话号码。删掉号码后，这封信就可以刊登了，信中的情感仍然是正面的。

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn delicious! I’ll be back tomorrow.
```

对于这条英文评论，预期输出如下。

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

只把“Damn delicious!”替换为“Very tasty!”（很好吃！），再发送一次请求。预期输出如下。

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

两种情况下，顾客都对食物感到满意。要测试顺序的影响，交换 RULES 和 INPUT 两个块的位置，保持各自的内容不变，分别比较三个字段。

---

## 示例 2　商品筛选 {#2_1}

**任务：**决定是否要在网站上展示某个产品。即使其他条件都符合要求，但没有认证的产品仍应被隐藏。

**带有产品描述的版本**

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

预期的决定是隐藏该产品。高评分并不能替代缺少认证的问题。

**包含明确规则列表的版本**

应用程序已经确认`Certification`和`In stock`中的值都是有效的。在调用模型之前，系统会发送那些缺少或未知所需字段的记录以供人工审核。如果没有进行这种检查，`Otherwise`分支可能会错误地允许某些内容的显示。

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

第二个提示词增加了库存条件，并删除了描述。这表明需求发生了变化。为了进行测试，保持两种变体的所有规则和字段不变。

---

## 示例 3　自提点包裹验收 {#3}

取货计数器仅接受密封完好且未损坏的箱子。应用程序会将检查结果作为单独的字段接收。高卖家评分不能替代检查结果。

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

预期结果为 `INSPECT`。第二个版本把 INPUT 移到 RULES 前面，所有字段和措辞保持不变。再用 `BROKEN` 和 `INTACT` 分别测试这两个版本，预期标签依次为 `HOLD` 和 `ACCEPT`。如果字段已经结构化，用普通代码判断这三种情况更简单，成本也更低。模型可以用在前一步，从自由格式的检查报告中提取特征。

---
