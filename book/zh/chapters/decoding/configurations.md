# 10. 建议的初始配置 {#10}

**运行§10.3和§10.4**，使用两个终端，`curl`和一个[GGUF型号的本地服务器](#prompt-order-reproduction)。只使用服务器启动和健康检查指令。让它运行在第一个终端。在第二个中，将一个完整的请求保存为新文件夹中的`request.json`，并运行[命令在§10.4中](#104-json-gbnf)。替换下次运行的文件内容。本章中的其他块是设置与你自己的`prompt`结合。

第10.3节和第10.4节使用默认的`POST /completion`端点。请自行测试你的模型性能。

## 10.1 聊天与通用场景 {#101-chat-general}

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

测试普通对话以及必须保持名称或数字原样的请求。

---

## 10.2 无语法约束的分类与提取 {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

该模式会选择得分最高的候选项。如果应用程序使用了特定标签，请分别检查其有效性和正确性。

---

## 10.3 使用 GBNF 或 JSON Schema 分类 {#103-classification-gbnf-json-schema}

默认`POST /completion`端点支持`json_schema`格式的模式。将此内容作为`application/json`发送。服务器会返回生成的文本作为`content`。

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

预期值为 `false`。只把输入记录中的 YES 改为 NO，确认结果变为 `true`。模式允许这两个值，只能验证输出形式。

---

## 10.4 使用 GBNF 严格约束 JSON {#104-json-gbnf}

该语法定义了一个单一字段 `code` 以及两个允许的值。在将语法字符串嵌入 JSON 时，需要再次转义反斜杠。

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

将请求体保存在 `request.json` 中，并执行 `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`。期望在 `content` 中得到一个完整的对象 `{"code":"blue"}`。如果生成的数量达到上限，请检查该对象是否完整。 [原生llama-server API](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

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

> 当 `top_k = 0` 被禁用时，[top_p](#23-top-p-nucleus-sampling){.term-link} 和 [min_p](#24-min-p){.term-link} 会处理自适应过滤功能。
>
> 这种创意写作设置允许使用多种词汇。轻微的重复惩罚机制会回顾过去256个词元。 `repeat_last_n` 的设置用于控制惩罚历史记录。上下文窗口的大小保持不变。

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

当需要多个可能的解决方案时，需要生成多个方案，并对每个方案进行测试。

---

## 10.7 另一种选择：Mirostat {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

当使用`tau = 5`时，目标平均惊喜值约为每个选定的词元五比特。这种实现方式在温度计算之后会单独使用一个Mirostat分支进行处理。 [Mirostat的操作方式](#72-mirostat)

---
