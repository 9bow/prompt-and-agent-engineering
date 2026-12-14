# 분류 프롬프트 템플릿 {#11_1}

서비스는 세 가지 결정 사항이 있습니다. 알려진 위반 사항만으로도 기록을 거부할 수 있습니다. 알려진 위반 사항이 없으나 필수 기능이 누락된 경우 검토를 위해 기록을 전송합니다. 승인은 모든 필수 기능이 알려져 있고 모든 규칙이 통과되어야 합니다.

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

여기서 답은 `{"can_be_used":false}`입니다. 알려지지 않은 폭력 필드는 이미 확립된 거부 이유를 무효화할 수 없습니다. 애플리케이션은 `null` 값을 사람의 검토자에게 라우팅합니다. 결과 소비자와 이 의미를 합의하세요.

표의 각 행에서는 두 필드만 바꿉니다. `Real photo`는 YES로, `Nudity`와 `Hate symbols`는 모두 NO로 고정합니다. 별도 실험에서 [Qwen3.5-4B Q6_K](#prompt-order-reproduction)의 판정을 기댓값과 비교했습니다. 위 블록 끝에 줄바꿈을 붙이지 않고 `/completion`에 보냈으며, 대조 실험의 설정과 아래 스키마를 사용했습니다.

| 유명인 | 폭력 | 예상 | Qwen |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | 줄이 제거됨 | `null` | **`true`** |
| NO | NO | `true` | `true` |

세 번째 줄에서 서버는 유효한 JSON을 반환했지만, 필수 필드가 누락된 상태로 모델이 게시를 승인했습니다. 줄을 제거하면 확인이 해결되지 않습니다. 네 번째 줄만 명시적으로 `Violence: NO`를 확인합니다. 필드 유형과 값을 참조와 비교하세요.

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

[완전히 레이블링된 기록에 대한 실험](#103-classification-gbnf-json-schema)에는 두 값만 필요했습니다. 여기서는 애플리케이션이 세 번째 상태를 필요로 합니다.

**필드가 추출된 후**, 애플리케이션은 모델 없이 결정을 확인할 수 있습니다. 함수는 먼저 기록을 거부할 알려진 이유를 찾은 다음, 누락된 정보를 확인합니다. 이 단계를 반대로 하면 첫 번째 줄을 사람의 검토용으로 잘못 전송하게 됩니다.

**시작하기 전에** 함수를 `policy.py`에 저장하세요. 같은 폴더에서 `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"`를 실행하세요. `None False`를 예상하세요. 이는 모델 서버 없이 로컬에서 두 Python 사전에 규칙을 확인합니다.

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

Python의 `None`은 JSON에서 `null`로 변환됩니다. 필드 추출의 정확성을 각각 평가하세요.

!!! analogy "일상 속 비유"
    금지 물품이 들어 있다고 표시된 소포는 무게를 기록하지 않았어도 접수를 거부합니다. 내용물은 허용되지만 필수 항목인 무게가 빠졌다면 먼저 무게를 잽니다. 선택 사항인 선물 카드란이 비어 있어도 발송에는 문제가 없습니다.

## 템플릿을 수정합니다 {#10_1}

<span id="102"></span><span id="104"></span>**필드를 추출할 때 의미를 보존하세요.** 정보가 누락된 경우 `UNKNOWN`을 사용하세요. `NO`는 해당 기능이 확인되었으나 부재임을 의미합니다.

<span id="103-override-"></span><span id="105"></span>**규칙 간 충돌을 해결하세요.** 거부하기에 충분한 단일 기능을 명시하세요. 승인에 유리한 모든 다른 필드를 가진 기록을 테스트하세요.

<span id="101"></span><span id="106"></span>**한 번에 하나씩 변경하세요.** 첫 번째 비교에서는 전체 데이터 블록을 이동하세요. 별도의 비교에서 해당 블록 내의 단일 필드 이동을 테스트하세요.

<span id="107-chain-of-thought"></span>**검증할 수 있는 근거를 남기세요.** 애플리케이션에 판단 이유가 필요하면 규칙 이름이나 입력 레코드에서 인용한 문구를 요청하세요. 인용문은 원문과 대조합니다. 위 스키마는 `can_be_used`만 허용합니다. `rule`이나 `evidence`를 포함하려면 스키마를 확장하고 응답 검사도 수정하거나, 설명을 별도로 요청하세요.
