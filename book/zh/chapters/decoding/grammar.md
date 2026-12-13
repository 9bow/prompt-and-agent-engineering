# 4. 语法（GBNF） {#4-grammar-gbnf}

## 4.1 语法的作用 {#41-grammar}

GBNF描述了有效的字符串。解码器会跟踪生成的词元的前缀解析状态，包括嵌套结构。只有当该词元的文本与该状态兼容时，才会接受该词元。按照语法完成的输出遵循其语法规则。外部停止操作可能会使客户端仅保留一个前缀。

## 4.2 JSON Schema 与结构化输出 {#42-json-schema}

为所使用的端点选择请求格式。

- 对于`/completion`，提供`json_schema`或`grammar`。请参阅§10中的[两个完整的请求](#103-classification-gbnf-json-schema)。
- 对于`/v1/chat/completions`，将下面显示的`response_format`字段放在请求体中的与`messages`相同的位置。

llama.cpp会将支持的JSON Schema子集转换为语法。某些约束可能会被省略。使用完整的验证工具对完成后的对象进行验证，以确保其符合你的Schema要求。 [JSON Schema support in llama.cpp](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/grammars/README.md#json-schemas--gbnf)

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "classification",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "label": { "type": "string", "enum": ["positive", "negative", "neutral"] },
          "confidence": { "type": "number" }
        },
        "required": ["label", "confidence"],
        "additionalProperties": false
      }
    }
  }
}
```

## 4.3 与贪心解码的兼容性 {#43-greedy}

无论是贪心解码还是随机采样，都是以一个活跃的语法为基础进行工作的。贪心算法会在剩余的候选项中选择出一个得分最高的词元。而随机采样则可以在多个过滤器留下多种可能性时，选择不同的后续路径。

### 得分最高的词元不合法时会怎样？ {#_8}

假设`maybe`在`{"answer":`之后具有最高分数，但该字段必须是布尔类型。语法掩码会移除`maybe`。如果llama.cpp先尝试使用没有掩码的候选项，那么在被拒绝后它会重新尝试使用带有掩码的候选项。这两种情况都不需要正值的温度。 [候选项验证命令](#11)

### 生成后需要检查什么 {#_9}

将文本解析为JSON格式，然后检查类型和模式约束。最后将值与源数据进行比较。用`false`代替`true`的错误可以通过两种形式上的检查。

## 4.4 如何排查语法问题 {#44-grammar}

1. 对于截断的JSON数据，检查停止原因`n_predict`、可用的上下文以及`stop`字符串。确认应用程序能够收集传输响应中的每一部分数据。
2. 如果响应已经完成，但字段内容不符合预期，请验证端点、参数名称，以及你所使用的JSON Schema关键词的支持情况。
3. 如果类型是正确的，但某个数值是错误的，那么需要使用已知答案的示例来测试提示词和数据。仅仅提高前 K 个分类的准确性并不能解决分类错误的问题。

---
