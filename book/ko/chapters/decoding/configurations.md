# 10. 권장 시작 구성 {#10}

**§10.3과 §10.4를 실행하려면** 두 터미널을 사용하세요. `curl`과 [GGUF 모델을 갖춘 로컬 서버](#prompt-order-reproduction). 서버 시작 및 건강 상태 확인 지침만 사용하세요. 첫 번째 터미널에서 계속 실행 상태를 유지하세요. 두 번째 터미널에서 새 폴더에 하나의 완전한 요청을 `request.json`으로 저장한 후 [§10.4의 명령](#104-json-gbnf)을 실행하세요. 다음 실행을 위해 파일 내용을 교체하세요. 이 장의 다른 블록들은 사용자 정의 `prompt`와 결합할 설정입니다.

10.3절과 10.4절에서는 기본 `POST /completion` 엔드포인트를 사용합니다. 직접 사용하는 모델에서 품질을 평가하세요.

## 10.1 채팅/일반 {#101-chat-general}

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

일반 대화와 이름이나 숫자를 그대로 보존해야 하는 요청을 모두 테스트하세요.

---

## 10.2 문법 없이 분류 및 추출 {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

이 모드는 남아 있는 후보 중 점수가 가장 높은 것을 고릅니다. 애플리케이션이 레이블을 사용한다면 허용된 값인지, 내용상 정답인지 따로 확인하세요.

---

## 10.3 GBNF 또는 JSON 스키마를 사용한 분류 {#103-classification-gbnf-json-schema}

네이티브 `POST /completion`은 `json_schema`에 스키마를 수락합니다. 이 바디를 `application/json`으로 보내세요. 서버는 생성된 텍스트를 `content`로 반환합니다.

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

`false` 값을 예상합니다. 입력 기록에서 YES를 NO로 변경한 후 값이 `true`로 되는지 확인합니다. 스키마는 두 가지 값을 모두 허용하며 형식만 검증합니다.

---

## 10.4 GBNF와 엄격한 JSON {#104-json-gbnf}

이 문법은 단일 필드 `code`와 두 가지 허용된 값을 정의합니다. JSON에 문법 문자열을 임베딩할 때 백슬래시를 두 번 더 이스케이프합니다.

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

요청 본문을 `request.json`에 저장하고 `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`을 실행하세요. 예상한 객체 `{"code":"blue"}`가 `content` 필드 안에 있어야 합니다. 생성 한도에 도달했다면 객체가 끝까지 생성됐는지 확인하세요. [llama-server 기본 API](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 10.5 창작 글쓰기와 이야기 만들기 {#105-storytelling}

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

> `top_k = 0`으로 top-K 필터를 끄면 [top_p](#23-top-p-nucleus-sampling){.term-link}와 [min_p](#24-min-p){.term-link}가 확률 분포에 따라 후보를 걸러 냅니다.
>
> 이 창작 글쓰기 설정은 단어 선택의 폭을 넓힙니다. 경미한 반복 페널티는 마지막 256개 토큰을 되돌아봅니다. `repeat_last_n` 설정은 페널티 역사를 제어합니다. 문맥 창 크기는 그대로 유지됩니다.

---

## 10.6 코드 생성 {#106-code-generation}

```json
{
  "temperature": 0.2,
  "top_k": 40,
  "top_p": 0.9,
  "min_p": 0.05,
  "repeat_penalty": 1.0
}
```

여러 가지 가능한 해결책이 필요할 때는 여러 개를 생성한 후 각각에 대해 테스트를 실행합니다.

---

## 10.7 Mirostat를 대안으로 {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

`tau = 5`일 때 목표 평균 정보량은 선택한 토큰 하나당 약 5비트입니다. 이 구현에서는 온도를 적용한 뒤 별도의 Mirostat 경로를 따릅니다. [Mirostat의 작동 원리](#72-mirostat)

---
