# 分类任务的提示词模板 {#11_1}

该服务有三种可能的决策方案。如果已知存在违规行为，则可以直接拒绝该记录。如果虽然不存在已知的违规行为，但某个必需的功能缺失，那么仍需将相关记录提交进行审核。要获得批准，必须确保所有必需的功能都已满足，并且所有规则都得到满足。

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

这里的答案是 `{"can_be_used":false}`。未知的暴力行为无法撤销已经确定的拒绝理由。该应用程序将 `null` 分配给人工审查者。对于这些含义，请与任何使用该结果的人达成一致。

每一行都指定了两个字段的值。其中，`Real photo`表示设置为“YES”，而`Nudity`和`Hate symbols`则分别表示设置为“NO”。我们在一个独立的运行中对预期的结果与[Qwen3.5-4B Q6_K](#prompt-order-reproduction)进行了比较。我们使用下面的配置设置，将上面的代码直接发送到`/completion`中，没有使用换行符。

| 知名人士 | 暴力 | 预期 | 文选 |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | 行已删除 | `null` | **`true`** |
| NO | NO | `true` | `true` |

第三行中，服务器返回了有效的 JSON，但模型在缺少必填字段的情况下批准了发布。删掉这一行意味着检查结果仍然未知。只有第四行明确给出了 `Violence: NO`。对照参考答案时，既要检查字段类型，也要检查字段值。

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

在[对完全标注过的记录进行的实验](#103-classification-gbnf-json-schema)中，只需要两个值即可。而在这里，应用程序需要第三个状态值。

**提取出各个字段后**，应用就可以直接用代码核对决定。下面的函数先查找已知的拒绝理由，再检查信息是否齐全。如果颠倒顺序，第一行就会被错误地转交人工审核。

**在开始之前**。将函数保存为 `policy.py`。在同一文件夹中运行 `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"`。预期结果为 `None False`。此过程会在没有模型服务器的情况下，对两个Python字典中的规则进行本地检查。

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

Python的 `None` 在JSON中变为 `null`。分别评估字段提取的准确率。

!!! analogy "生活中的例子"
    如果包裹上标有“含有违禁物品”的标签，即使没有人记录其重量，该包裹仍会被拒绝运输。如果包裹的内容是允许的，但缺少所需的重量信息，那么需要先对包裹进行称重。对于可选的礼品卡来说，一个空的字段并不会影响运输流程。

## 调整模板 {#10_1}

<span id="102"></span><span id="104"></span>**在提取字段时保留原始含义。**当信息缺失时，使用`UNKNOWN`来表示；而`NO`则表示该特征已被检查，但发现该特征并不存在。

<span id="103-override-"></span><span id="105"></span>**解决规则之间的冲突。** 明确只有某个特定特征就足以导致拒绝。测试一个记录，其中其他所有字段都倾向于赞成批准。

<span id="101"></span><span id="106"></span>**一次只改变一项内容。** 在第一次比较中，移动整个数据块。在单独的比较中，尝试只移动其中的一个字段。

<span id="107-chain-of-thought"></span>**保留可核实的证据。** 如果应用需要理由，可以要求模型提供规则名称或输入记录中的原文，并对照来源核实引文。上面的模式只允许 `can_be_used` 字段。要加入 `rule` 或 `evidence`，可以扩展模式并更新响应检查逻辑，也可以另行请求解释。
