# 10. llama.cpp 常见任务的初始配置 {#10}

**练习 10.3 和 10.4 的准备工作。** 打开两个终端窗口，准备好 `curl` 和一个[运行 GGUF 模型的本地服务器](#prompt-order-reproduction)。

1. 在第一个终端中，从包含模型的文件夹运行 `llama-server`。让它持续运行。如果你在这个终端中看到服务器的消息，并且没有提示词用于输入命令，这就是正确的情况。
2. 在第二个终端中，运行命令 `curl -fsS http://127.0.0.1:8080/health`。如果模型仍然正在加载中，请稍后重新检查。等待状态变为 `ok`。
3. 在第二个终端中，切换到一个空的工作目录。将§10.3 或§10.4 中的某个完整请求保存为 `request.json`。从该目录运行[§10.4 中的命令](#104-json-gbnf)。对于第二个实验，重新填充文件的内容，然后再次运行该命令。

在这两个实验中，都使用了本地的 `POST /completion` 端点。本章中的其他部分负责配置相关设置，你也需要将这些设置中的 `prompt` 信息添加到这些配置中。请自行测试你模型的结果质量。

## 10.1 日常对话 {#101-chat-general}

```json
{
  "temperature": 0.7,
  "top_k": 40,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.1,
  "repeat_last_n": 64
}
```

在请求中评估答案时，不仅要考虑常规对话中的情况，还要确保保留名称或数字的原样。

---

## 10.2 不使用语法约束的分类与信息提取 {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

当 `temperature = 0` 且 `top_k = 1` 时，解码器会从剩余的候选词元中选择得分最高的那个。在分类过程中，需要检查获得的标签是否包含在允许使用的标签列表中，以及该标签是否适用于这个示例。

---

## 10.3 使用 JSON Schema 约束的分类 {#103-classification-gbnf-json-schema}

在这个示例中，模型根据照片的描述来判断是否允许发布该照片。该模式只定义了一个逻辑字段：`can_be_used`。请将下面的请求发送到 llama.cpp 服务器的 `POST /completion` 端点，内容类型为 `application/json`，`json_schema` 字段中则包含相应的模式定义。服务器响应的 `content` 字段中包含了生成的文本。

```json
{
  "prompt": "If Famous person is YES, can_be_used must be false; otherwise true. Famous person: YES. Return a JSON object with boolean can_be_used.",
  "temperature": 0,
  "repeat_penalty": 1,
  "n_predict": 64,
  "json_schema": {
    "type": "object",
    "properties": {
      "can_be_used": {
        "type": "boolean"
      }
    },
    "required": [
      "can_be_used"
    ],
    "additionalProperties": false
  }
}
```

如果描述中写着 `Famous person: YES`，预期结果是 `can_be_used` 为 `false`。现在只把提示词末尾的 `Famous person: YES` 改为 `Famous person: NO`。保持规则不变，检查字段值是否变成了 `true`。这两种取值都符合 JSON 模式。

---

## 10.4 如何用 GBNF 指定 JSON 格式 {#104-json-gbnf}

要将响应以 JSON 格式发送给模型，GBNF 语法只允许使用一个名为 `code` 的字段，其值为 `red` 或 `blue`。所需颜色的选择由提示词中的指令决定。在 JSON 中，当字符串被输出时，语法字符串中的反斜杠需要再次被转义。

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

将请求体保存到 `request.json`，然后执行 `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`。

**为什么在输出中可以看到反向的垂直杠号？** 这是因为服务器本身返回了 JSON 对象，而模型生成的文本被作为字符串传递给 `content` 字段。因此，在服务器的响应中，你会看到类似 `"content":"{\"code\":\"blue\"}"` 这样的内容。字符串周围的引号被括在花括号中。

将服务器的响应解释为 JSON 格式，并读取 `content` 字段。期望的值是字符串 `{"code":"blue"}`。现在，将这个字符串本身解释为 JSON 格式，并将 `code` 字段的值与 `blue` 比较。如果由于限制导致生成失败，第一种解释可能会成功，而第二种解释则会检测到不完整对象。[Native API llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 10.5 创意写作与故事创作 {#105-storytelling}

```json
{
  "temperature": 0.9,
  "top_k": 0,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.15,
  "repeat_last_n": 256
}
```

> `top_k = 0`（禁用状态）– 我们依赖[top_p](#23-top-p-nucleus-sampling){.term-link}和[min_p](#24-min-p){.term-link}来实现自适应滤波。
>
> 在这种模式下，有大量的词元可供用于创作文本。惩罚机制 `repeat_penalty = 1.15` 会考虑最近的 256 个词元。参数 `repeat_last_n` 决定了惩罚历史的深度。上下文窗口的大小保持不变。

---

## 10.6 代码生成 {#106-code-generation}

```json
{
  "temperature": 0.2,
  "top_k": 40,
  "top_p": 0.9,
  "min_p": 0.05,
  "repeat_penalty": 1.0
}
```

为了比较一个任务中的几种代码变体，使用相同的提示词生成这些代码变体。然后对每个变体运行相同的测试集。

---

## 10.7 使用 Mirostat v2 生成文本 {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

当 `tau = 5` 时，Mirostat 的目标是让选出的词元平均每个携带 5 比特的信息量。在这个实现中，先做温度缩放，再进入 Mirostat 专用的采样分支。[Mirostat 的工作原理](#72-mirostat)

---
