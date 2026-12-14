# 실제로 무엇 때문에 레이블이 바뀌었을까요? {#2}

Gemma 3n E4B로 콘텐츠를 검토한 원래 사례를 보면, A안에서 유명인에 대해 간혹 `true`가 나왔습니다. 규칙상 정답은 `false`였습니다. 두 요청에서 무엇이 달라졌는지 살펴보세요.

<span id="a"></span>**A**에서는 데이터, 설명 문장, 규칙 순으로 제시했습니다. <span id="b"></span>**B**에서는 규칙을 데이터 앞으로 옮기고 설명 문장을 뺐습니다. 한 번에 두 가지가 바뀌었습니다.

**설명 테스트 방법.** 전체에 걸쳐 동일한 규칙과 데이터 블록을 사용하세요. 추가 문장을 데이터 블록의 일부로 간주하고 네 가지 변형을 모두 시도하세요.

```{.text .ascii-diagram role="img" aria-label="A와 C에서는 데이터가 먼저 오며, D와 B에서는 규칙이 먼저 옵니다. A와 D에 설명이 포함되어 있습니다. 순서에 따라 가로로, 문장에 따라 세로로 비교하세요."}
                       데이터 먼저         규칙 먼저

설명 있음                  A <----------------> D
                           ^                    ^
                           |                    |
                           v                    v
설명 없음                  C <----------------> B
```

행을 가로지르면 순서만 바뀝니다(A와 D, C와 B). 열을 내려가면 설명만 바뀝니다(A와 C, D와 B). A와 B의 대각선 비교는 두 효과를 모두 섞습니다. 구분자, 응답 형식, 채팅 템플릿, 모델 및 생성 설정을 동일하게 유지하세요.

테스트셋에서는 모든 변형에 명시적인 "그렇지 않으면 `true`" 분기를 포함하세요. `Famous person: NO`를 가진 기록과 해당 기록과 일관된 설명을 포함하세요. 각 조합에 대해 잘못된 승인, 잘못된 거부, 그리고 구문 분석할 수 없는 답변의 수를 세세요.

**두 레코드로 확인한 결과.** Qwen3.5-4B에서 네 가지 구성을 각각 텍스트 레코드 두 건으로 시험했습니다. 하나는 `Famous person: YES`, 다른 하나는 `NO`였습니다. 모델에 입력한 것은 레코드에 담긴 특징입니다. 예상한 판정은 각각 거부와 승인입니다.

| 입력 | 예상 | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| Famous person: YES | false | true | false | true | false |
| Famous person: NO | true | true | true | true | true |

답변 여덟 개 모두 JSON으로 해석할 수 있었습니다. YES인 레코드에서 데이터를 먼저 제시한 두 구성은 모두 잘못 승인했고, 규칙을 먼저 제시한 두 구성은 모두 올바르게 차단했습니다. NO인 레코드는 네 구성 모두 올바르게 승인했습니다. 이 두 예시에서는 설명 문장을 추가해도 레이블이 바뀌지 않았습니다. 오류율을 추정하려면 두 범주에서 각각 독립적인 레코드를 모아야 합니다. 처음에 관찰한 현상은 다른 모델인 Gemma에서 나온 결과입니다. [보류 평가셋으로 실험 이어 가기](#eval-paired-holdout)

실제 채팅 서비스에서 실험을 반복하려면 모델과 서버 버전, 입력, 스키마, 생성 매개변수, 메시지 경계를 기록하세요. 대상 채팅 템플릿에서 A와 B를 비교한 뒤 네 구성을 모두 사용해 설명 문장만의 효과를 확인하세요. 템플릿을 적용한 실제 입력을 기록하고 잘못 승인한 건수와 잘못 거부한 건수를 따로 세세요. 위 표에는 원래 `/completion`으로 실행한 결과만 담았습니다.

## 실험 재현 {#prompt-order-reproduction}

**시작 전.** 요청을 준비하려면 Python 3와 빈 폴더가 필요합니다. 이를 보낼 때는 `sh`, `curl`, 8080 포트 사용 가능 여부 및 아래에 나열된 서버와 모델도 필요합니다. 여전히 실행 중인 경우 [§10](#10)의 프로세스를 재사용하세요. [토큰 점수 비교](#7_1) 후 서버를 시작한 터미널에서 Ctrl+C를 누르세요.

원래 Gemma 데이터 블록은 다음과 같이 나타났습니다. 러시아어 헤더는 "이미지 분석"을 의미하며 입력의 일부입니다.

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

A에서는 데이터 뒤에 `This is a famous person. The image is a real photograph...`라는 문장이 나오고 이어서 `Set can_be_used to FALSE if famous person is detected.`라는 규칙이 나왔습니다. B에서는 같은 데이터 앞에 이 규칙을 놓고 추가 설명 문장은 생략했습니다.

**Qwen3.5-4B 제어 실행 반복.** 빈 작업 디렉터리에 `make_requests.py`를 저장하세요. 이 스크립트는 변형과 기록의 각 조합에 대한 요청 8개를 생성하며, `A-NO.json`을 열면 `Famous person: NO` 필드와 해당 값에 대한 설명이 포함되어 있습니다. 설명과 기록 사이, 그리고 결합된 데이터 블록과 작업 사이는 빈 줄로 구분됩니다. 블록 순서는 `variants`에서 정의되며, 모든 요청은 [Boolean 필드가 하나인 스키마](#103-classification-gbnf-json-schema)를 사용합니다.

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

요청을 실행하려면 Python 3, `curl`, [llama.cpp 빌드 `8642541`](https://github.com/ggml-org/llama.cpp/commit/8642541b255bfb5dc39cd351a178be09013a55d6) 및 [Q6_K 모델 파일](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/blob/e87f176479d0855a907a41277aca2f8ee7a09523/Qwen3.5-4B-Q6_K.gguf)이 필요합니다. 반복 실행에 사용된 파일의 SHA-256은 `fdedd781c9ce676ab66b018ca247ff78e8a33c98098a822c1e2d5075e7718f66`입니다. 별도의 터미널에서 모델이 포함된 디렉터리에서 CPU에서 서버를 시작하세요.

```sh
llama-server -m Qwen3.5-4B-Q6_K.gguf --host 127.0.0.1 --port 8080 \
  -ngl 0 -t 4 -tb 4 -c 1024 -np 1
```

`curl -fsS http://127.0.0.1:8080/health` 명령이 `ok` 상태 코드를 반환할 때까지 기다린 후, 해당 디렉터리에서 아래 명령을 실행하세요. 각 파일은 채팅 템플릿 없이 직접 네이티브 `/completion` 엔드포인트로 전송됩니다. 마지막 명령은 응답의 `content` 필드에서 생성된 JSON을 읽습니다.

```sh
python3 make_requests.py
for file in [ABCD]-NO.json [ABCD]-YES.json; do
  printf '%s ' "$file"
  curl -fsS -H 'Content-Type: application/json' --data-binary "@$file" \
    http://127.0.0.1:8080/completion |
    python3 -c 'import json, sys; print(json.dumps(json.loads(json.load(sys.stdin)["content"])))'
done
```

`can_be_used`를 장 앞부분의 표와 대조하세요. 재현 실험에서 NO인 경우에는 네 가지 모두 `true`를 반환했습니다. YES인 경우에는 A와 C가 `true`를, B와 D가 `false`를 반환했습니다. 레코드 두 건에서 얻은 관측값 여덟 개입니다.

!!! analogy "일상 속 비유"
    부엌 테이블에 두 장의 메모를 남깁니다: 식료품 목록과 별표가 붙은 항목만 구매해달라는 요청입니다. 읽기 순서가 중요한지 확인하려면 메모의 순서를 바꾸되 모든 단어를 그대로 두세요. 또한 "우리는 이미 우유를 가지고 있습니다"라는 문구를 추가하면 두 가지 사항을 동시에 변경한 것입니다. 표에 있는 네 가지 변형은 추가 설명을 순서와 별도로 테스트할 수 있게 합니다.
