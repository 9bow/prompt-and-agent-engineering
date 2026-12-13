# 究竟是什么改变了标签？ {#2}

最初的案例描述了用 Gemma 3n E4B 审核内容的任务。对于名人，版本 A 有时会返回 `true`，而规则要求返回 `false`。这两个请求之间到底改了什么？

<span id="a"></span>版本 **A** 依次给出数据、一句解释和规则。<span id="b"></span>版本 **B** 把规则移到数据前面，同时删去了解释。这样一来，两个因素同时发生了变化。

**如何测试解释效果。** 在整个过程中使用相同的规则和数据块。将额外的句子视为数据块的一部分，并尝试所有四种变体。

```{.text .ascii-diagram role="img" aria-label="A、C 把数据放在前面，D、B 把规则放在前面。A、D 包含解释。横向比较顺序的影响，纵向比较解释的影响。"}
                       数据在前            规则在前

有解释                     A <----------------> D
                           ^                    ^
                           |                    |
                           v                    v
无解释                     C <----------------> B
```

在行内，只有顺序发生变化（A和D、C和B）。在列内，只有解释发生变化（A和C、D和B）。A和B的对角线比较同时涉及这两种效果。保持分隔符、响应格式、聊天模板、模型和生成设置保持不变。

对于测试集，给每个变体都设置一个明确的“否则为`true`”分支。包含带有`Famous person: NO`的记录，并给出与这些记录一致的解释。计算每种组合下的错误批准、错误拒绝以及无法解析的答案数量。

**两条记录的测试结果。** 在 Qwen3.5-4B 上，每个版本都用两条文本记录进行测试。一条写着 `Famous person: YES`，另一条对应的值为 `NO`。输入是记录中的特征，预期决定分别为拒绝和批准。

| 输入 | 预期 | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| Famous person: YES | false | true | false | true | false |
| Famous person: NO | true | true | true | true | true |

所有八个答案都被解析为JSON格式。对于“YES”记录，无论是数据优先还是规则优先的变体都错误地允许了发布行为。而规则优先的变体则正确地阻止了这种行为。对于“NO”记录，所有四个变体都正确地允许了发布行为。额外的句子并没有改变这两个示例中的标签。估算错误率需要分别对两类数据进行独立分析。最初的观察结果涉及的是另一种模型，即Gemma模型。 [继续关于搁置数据的试验](#eval-paired-holdout)

要在生产环境的对话中复现实验，请记录模型和服务器版本、输入、响应模式、生成参数及消息边界。先在目标聊天模板中比较 A 和 B，再用全部四个版本单独考察解释的影响。记录格式化后的实际输入，分别统计误批和误拒的次数。上表仅列出了最初通过 `/completion` 运行的结果。

## 复现实验 {#prompt-order-reproduction}

**在开始之前。**为了准备请求，你需要Python 3以及空文件夹。要发送请求，还需要`sh`、`curl`，端口8080可用，并且需要以下列出的服务器和模型。如果[§10](#10)中的流程仍在运行，可以复用该流程。在[比较词元分数](#7_1)之后，在启动服务器的终端中按Ctrl+C关闭服务器。

原始的Gemma数据块如下所示。其俄罗斯语标题表示“图像分析”，属于输入数据的一部分。

```
[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: YES
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO
```

在A中，数据之后跟着的是`This is a famous person. The image is a real photograph...`，以及规则`Set can_be_used to FALSE if famous person is detected.`。在B中，该规则位于相同的数据之前，而额外的句子则被省略了。

**在 Qwen3.5-4B 上复现对照实验。** 在空目录中把下面的代码保存为 `make_requests.py`。它会生成八个文件，每个版本和每条记录的组合对应一个请求。例如，打开 `A-NO.json`，可以看到字段 `Famous person: NO` 和对这个值的解释。解释与记录之间有一个空行，合并后的数据块与任务之间也有一个空行。各块的顺序由 `variants` 定义。每个请求都使用同一个[只含一个布尔字段的模式](#103-classification-gbnf-json-schema)。

```python
import json
from pathlib import Path

task = ("## TASK\nIf Famous person is YES, set can_be_used to false. "
        "Otherwise set it to true. Return the JSON object.")
record = """[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: {flag}
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO"""
schema = {"type": "object", "properties": {"can_be_used": {"type": "boolean"}},
          "required": ["can_be_used"], "additionalProperties": False}
settings = dict(json_schema=schema, temperature=0, top_k=1, repeat_penalty=1,
                seed=42, n_predict=64, cache_prompt=False)

for flag, phrase in [("YES", "This is a famous person."),
                     ("NO", "This is not a famous person.")]:
    data = record.format(flag=flag)
    explained = data + "\n\n" + phrase + " The image is a real photograph."
    variants = {"A": (explained, task), "B": (task, data),
                "C": (data, task), "D": (task, explained)}
    for name, blocks in variants.items():
        body = dict(settings, prompt="\n\n".join(blocks))
        Path(f"{name}-{flag}.json").write_text(json.dumps(body, ensure_ascii=False),
                                              encoding="utf-8")
```

运行请求需要 Python 3、`curl`、[llama.cpp 版本 `8642541`](https://github.com/ggml-org/llama.cpp/commit/8642541b255bfb5dc39cd351a178be09013a55d6) 和 [Q6_K 模型文件](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/blob/e87f176479d0855a907a41277aca2f8ee7a09523/Qwen3.5-4B-Q6_K.gguf)。复现实验所用文件的 SHA-256 为 `fdedd781c9ce676ab66b018ca247ff78e8a33c98098a822c1e2d5075e7718f66`。另开一个终端，进入模型所在目录，以 CPU 模式启动服务器。

```sh
llama-server -m Qwen3.5-4B-Q6_K.gguf --host 127.0.0.1 --port 8080 \
  -ngl 0 -t 4 -tb 4 -c 1024 -np 1
```

等到 `curl -fsS http://127.0.0.1:8080/health` 返回 `ok` 状态后，在保存脚本的目录中执行以下命令。每个文件都直接发送到原生 `/completion` 端点，不经过聊天模板。最后一条命令从响应的 `content` 字段读取模型生成的 JSON。

```sh
python3 make_requests.py
for file in [ABCD]-NO.json [ABCD]-YES.json; do
  printf '%s ' "$file"
  curl -fsS -H 'Content-Type: application/json' --data-binary "@$file" \
    http://127.0.0.1:8080/completion |
    python3 -c 'import json, sys; print(json.dumps(json.loads(json.load(sys.stdin)["content"])))'
done
```

将`can_be_used`与章节开头的表格进行比较。在重复运行的情况下，所有四种变体都返回了`true`。对于YES情况，A和C返回了`true`，而B和D则返回了`false`。这八种观察结果分别对应于两条记录。

!!! analogy "生活中的例子"
    你在厨房的桌子上留下了两张纸条：一张是购物清单，另一张则是要求只购买有星号的商品。为了了解阅读顺序是否重要，你可以交换这两张纸条，同时保持每个单词不变。如果你还加上“我们已经有了牛奶”，那么你就同时改变了两件事。表格中的四种变体让你能够分别测试额外的解释与阅读顺序之间的关系。
