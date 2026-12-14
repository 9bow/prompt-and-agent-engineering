# 4. 문법(GBNF) {#4-grammar-gbnf}

## 4.1 문법의 역할 {#41-grammar}

GBNF는 유효한 문자열을 기술합니다. 디코더는 생성된 접두사의 구문 분석 상태를, 중첩 구조를 포함하여 추적합니다. 해당 상태와 호환되는 텍스트를 가진 토큰만 허용합니다. 문법에 따라 완료된 출력은 그 문법에 따릅니다. 외부 정지 신호는 클라이언트에게 접두사만 남길 수 있습니다.

## 4.2 JSON 스키마와 구조화된 출력 {#42-json-schema}

사용하는 엔드포인트의 요청 형식을 선택하세요.

- `/completion`에 대해서는 `json_schema` 또는 `grammar`을 제공하세요. §10의 [두 가지 완전한 요청](#103-classification-gbnf-json-schema)을 참조하세요.
- `/v1/chat/completions`를 쓸 때는 아래의 `response_format` 필드를 요청 본문의 `messages`와 같은 수준에 넣으세요.

llama.cpp는 지원되는 JSON 스키마 하위 집합을 문법으로 변환합니다. 일부 제약 조건이 생략될 수 있습니다. 완료된 객체를 스키마에 대한 전체 검증기로 검증하세요. [llama.cpp의 JSON 스키마 지원](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/grammars/README.md#json-schemas--gbnf)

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

## 4.3 탐욕적 디코딩과의 호환성 {#43-greedy}

탐욕적 디코딩과 무작위 샘플링은 모두 활성 문법과 호환됩니다. 탐욕적 방법은 남은 유효한 후보들 중 최고점 후보를 선택하며, 필터가 여러 개를 남기면 샘플링은 다른 연속을 선택할 수 있습니다.

### 점수가 가장 높은 토큰이 문법에 어긋나면 어떻게 될까요? {#_8}

점수가 가장 높은 후보가 `maybe`라고 가정해 봅시다. 그런데 지금까지 출력된 내용은 `{"answer":`이고 이 필드는 불리언 값만 받습니다. 문법 마스크는 `maybe`를 제외합니다. llama.cpp가 먼저 마스크 없이 후보를 시도해 거부됐다면 마스크를 적용한 뒤 다시 시도합니다. 두 경로 모두 온도가 0이어도 작동합니다. [후보 검증 순서](#11)

### 생성 후 확인 사항 {#_9}

텍스트를 JSON으로 구문 분석한 뒤 자료형과 스키마 제약 조건을 확인하세요. 마지막으로 원본 데이터와 값을 대조하세요. 예를 들어 모델이 `true`를 반환했지만 정답이 `false`인 경우에도 두 형식 검사를 모두 통과할 수 있습니다.

## 4.4 문법 문제 디버깅 {#44-grammar}

1. 잘린 JSON에 대해서는 중지 이유, `n_predict`, 사용 가능한 문맥, `stop` 문자열을 검사하며, 스트리밍 응답의 모든 청크가 애플리케이션에 수집되었음을 확인합니다.
2. 답변이 완료되었으나 필드가 예상과 다르다면, 엔드포인트, 매개변수 이름, 그리고 사용된 JSON Schema 키워드에 대한 지원 여부를 확인하세요.
3. 타입은 맞으나 값이 틀렸다면, 알려진 정답이 있는 예시에서 프롬프트와 데이터를 테스트하세요. top-K 값을 늘리는 것만으로는 분류 오류를 해결할 수 없습니다.

---
