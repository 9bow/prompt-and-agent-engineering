# 사용자 관점에서 변경 사항 확인 {#agent-acceptance}

**시작 전.** `orders.py`와 [test_orders.py](#agent-script-parity)를 별도 폴더로 복사한 후 `python3 -m unittest -v test_orders`로 시작합니다. 네 가지 테스트가 모두 통과해야 합니다. diff에서 `-`로 표시된 줄을 `+`로 표시된 줄로 교체합니다. 수정된 구현으로 마무리하고 다섯 가지 테스트를 모두 유지합니다.

에이전트가 네 가지 자동 테스트가 통과했다고 보고했습니다. 지원팀은 수정을 출시할 수 있는지 확인하려 합니다. 티켓으로 돌아가세요. 고객은 번호 A-17을 제공했고 담당자는 Passage 매장을 선택했습니다. 곧 출시할 버전에서 담당자가 어떤 상태를 볼까요?

## 담당자가 보는 내용 {#agent-order-criteria}

수정된 [주문 서비스](#agent-order-example)를 사용하세요. 담당자가 접근 가능한 매장을 선택했습니다. 확인을 실행하기 전에 주문 기록에서 예상 답을 적어두세요. `orders.py`가 있는 디렉터리에서 명령을 실행한 후 각 결과를 표와 비교하세요.

| 명령 | 담당자에게 표시된 메시지 | 종료 코드 |
| --- | --- | ---: |
| `python3 orders.py --store depot --number ' a-17 '` | 수령 준비 완료 | 0 |
| `python3 orders.py --store passage --number A-17` | 발송 완료 | 0 |
| `python3 orders.py --store depot --number b-04` | 포장 중 | 0 |
| `python3 orders.py --store passage --number B-04` | 주문을 찾을 수 없음 | 1 |

마지막 두 행을 함께 읽으세요. 첫 번째 행은 B-04가 Depot에 존재하며, 저장된 번호의 공백이 매칭을 방해하지 않았음을 확인합니다. Passage에서의 “주문을 찾을 수 없음”은 이제 매장 간의 경계를 테스트합니다. 만약 B-04가 데이터 전체에서 완전히 누락되었다면, 동일한 응답은 그 경계에 대해 거의 정보를 제공하지 못합니다.

## 인수 검사의 근거 {#agent-acceptance-evidence}

인수 로그를 마크다운 파일로 저장하세요. 예를 들어 `md_protocols/20261210T111000Z-order-status-acceptance.md`입니다. 각 명령에 대해 프로그램 버전, 입력, 예상 출력, 실제 출력 및 종료 코드를 기록하세요. 네 가지 시나리오를 [자동 실행](#agent-script-parity)으로 제시할 수도 있습니다. [명세서](#agent-spec-example)는 상태 조회가 주문 데이터를 보존한다는 또 다른 약속을 합니다. 프로그램이 올바른 답을 출력하면서도 다른 기록을 변경할 수 있습니다. 또한 프로토타입의 각 CLI 호출은 새 목록으로 시작합니다.

이 코드를 `check_readonly.py`로 저장하세요. 파일을 `orders.py`와 같은 디렉터리에 두고 `python3 check_readonly.py`를 실행하세요. 이제 조회와 데이터 비교가 한 프로세스에서 이루어집니다. 호출 전에 스냅샷을 남겼으므로 답이 맞더라도 데이터가 바뀌면 알아낼 수 있습니다.

```python
from copy import deepcopy
from orders import ORDERS, find_status

before = deepcopy(ORDERS)
for store, number, expected in [
    ("passage", "A-17", "발송 완료"),
    ("passage", "B-04", None),
]:
    actual = find_status(ORDERS, store, number)
    if actual != expected:
        raise AssertionError((store, number, expected, actual))
    if ORDERS != before:
        raise AssertionError("Order records changed during lookup")
print("Order records were preserved after both a hit and a miss")
```

`python3 -O check_readonly.py`로 반복 실행하세요. 최적화 하에 [Python은 `assert` 문을 제거합니다](https://docs.python.org/3/using/cmdline.html#cmdoption-O). 여기에는 내부 호출도 포함됩니다. 조회는 별도의 줄에서 실행되며, `if` 조건은 두 모드 모두 결과와 기록을 확인합니다.

CLI를 통해 4개의 요청을 확인하고 두 개의 함수 호출이 기록을 보존함을 확인했습니다. 릴리스에 웹 폼이 포함된다면 담당자 계정을 사용하여 테스트 환경에서 Passage를 열고 A-17을 입력한 후 전송된 매장 코드를 검사하고 화면 **상태**를 확인하세요. 로컬 프로토타입은 조회와 명령줄을 포함합니다. 폼과 사용자 권한은 별도의 시나리오가 필요합니다.

!!! analogy "일상 속 비유"
    수도꼭지를 수리한 후 배관공은 두 개의 손잡이를 모두 시도합니다. 뜨거운 물과 찬물이 정상적으로 흐릅니다. 그런 다음 관절 아래에 마른 티슈를 대면 한 방울이 흡수됩니다. 주문 조회 또한 관찰 가능한 두 가지 결과가 있습니다. 담당자가 보는 것과 요청 중 데이터에 발생하는 것.

## 인수 검사 자체를 테스트하기 {#agent-independent-verification}

Passage 매장 담당자가 영수증에서 주문 번호를 복사합니다. 검색 필드는 `' a-17 '`를 포함하며 (따옴표는 경계를 표시합니다), 해당 주문은 존재합니다. [조회 명세서](#agent-spec-example)는 두 매장에서 동일한 비교 규칙을 요구합니다. 이 특정 조합에서 버그를 감지할 수 있을까요?

별도의 디렉터리에 작동하는 [orders.py](#agent-order-example), [test_orders.py (네 가지 테스트 포함)](#agent-script-parity), [check_readonly.py](#agent-acceptance-evidence)를 배치합니다. `key = number_key(number)`를 **`find_status` 내부**로 이동합니다. 이 실험에서는 해당 줄만 교체합니다.

```diff
-    key = number_key(number)
+    key = number_key(number) if store == "depot" else number.casefold()
```

이제 수정한 조회 함수는 Passage에서 담당자가 입력한 주문 번호 앞뒤의 공백을 그대로 둡니다. 각 명령을 실행하기 전에 결과를 예측해 보세요.

| 명령 | 작동 버전 | 수정된 줄 버전 |
| --- | --- | --- |
| `python3 -m unittest -v test_orders` | 네 가지 테스트 통과 | 네 가지 테스트 통과 |
| `python3 check_readonly.py` | 기록 보존 | 기록 보존 |
| `python3 orders.py --store passage --number ' a-17 '` | “발송 완료”, 종료 코드 0 | “주문을 찾을 수 없음”, 종료 코드 1 |

기존 테스트에서 공백이 있는 주문 번호를 입력하는 매장은 Depot뿐입니다. Passage에서는 공백이 없는 번호를 입력합니다. 읽기 전용 검사는 기록이 바뀌었는지만 확인합니다. `md_protocols/`의 마크다운 인수 기록에 두 코드 버전과 입력, 결과를 남기세요.

**다섯 번째 테스트의 예상 결과는 어디에서 가져와야 하나요?** 테스트가 손상된 `find_status`에서 예상 종료 코드를 유도한다고 가정하면, 함수는 `None`을 반환하므로 테스트는 종료 코드 1을 예상합니다. `passage / " a-17 "`에 대한 두 가지 확인을 비교합니다.

```{.text .ascii-diagram role="img" aria-label="잘못된 조회는 1로 종료됩니다. 동일한 조회에서 유도된 예상치도 1이므로 해당 테스트는 통과합니다. 명세서는 발송 완료와 종료 코드 0을 요구하므로, 독립적인 테스트는 실패합니다."}
passage / " a-17 "  -->  주문을 찾을 수 없음, 종료 코드 1
  |
  +--> 같은 find_status에서 구한 기댓값
  |    주문을 찾을 수 없음, 종료 코드 1 --> 버그를 놓침
  |
  +--> 명세와 A-17 기록에서 구한 기댓값
       발송 완료, 종료 코드 0 -----------> 버그를 발견함
```

명세서는 주변 공백을 무시하라고 명시합니다. A-17에 대한 Passage 기록은 “발송 완료”라고 합니다. 텍스트와 종료 코드 0을 모두 확인합니다.

### Passage에 대한 다섯 번째 테스트 {#agent-regression-suite}

[테스트 네 개를 담은 원래 파일](#agent-script-parity)에서 `OrderLookupTests` 클래스 끝에 이 메서드를 추가합니다. 처음 실행할 때는 `orders.py`에서 일부러 바꾼 줄을 그대로 두세요.

```python
    def test_spaces_in_passage_input(self):
        self.check_lookup("passage", " a-17 ", "발송 완료", 0)
```

`python3 -m unittest -v test_orders`를 실행하세요. 조회 명령의 종료 코드가 0이어야 하는데 1이어서 새 테스트만 실패합니다. 해당 줄을 `key = number_key(number)`로 되돌리고 테스트를 다시 실행하세요. 이제 다섯 개 모두 통과합니다. 실험에서 갱신한 `test_orders.py`를 프로젝트의 정상 버전 `orders.py` 옆에 복사하고 그곳에서 테스트를 다시 실행하세요. 이후의 변경 사항도 이 테스트 모음으로 확인합니다.

### 검증 도구는 누가 검증할까요? {#agent-verifier-audit}

구현자에게 명세와 일반 테스트를 제공하세요. 인수 전에 추가 입력을 선택하고 소스 기록에서 예상 답을 도출하세요. 이를 별도의 세션의 에이전트에 위임할 수 있습니다. 담당자의 동의와 예상 값을 비교하세요.

별다른 변경이 없는 깨끗한 작업 사본에서 **실제로 배포할 버전**을 테스트하세요. 검증 도구가 입력을 제공하고 출력과 종료 코드를 읽습니다. 정답 자료와 보고서도 검증 도구가 관리하게 하세요. 테스트 대상 프로그램은 자신의 작업 디렉터리에 쓸 수 있습니다.

에이전트가 다른 예상 답안을 제안하면, 규칙이 변경되었는지 요구 사항 소유자에게 확인하세요.

| 실패할 수 있는 경우 | 출시 전에 어떻게 포착하나요 |
| --- | --- |
| 알려진 결함이 있는 프로그램을 허용합니다 | 실험에서 두 버전을 모두 실행하세요. 제어 쿼리가 이를 구분해야 합니다. |
| 올바른 프로그램을 거부합니다 | 조회가 미리 매장과 번호로 인덱스를 구축한다고 가정합니다. 명세서가 올바른 상태를 약속하면, 인덱스와 행 스캔 모두 통과해야 합니다. 특정 내부 호출 횟수를 요구하려면 별도의 정당화가 필요합니다. |

사용자 합의에 따라 유효한 추가 사례가 도출됩니다. 명세서에 내부 하이픈에 대한 언급이 없다면, 새로운 하이픈 규칙을 가진 숨겨진 테스트는 사후적으로 요구사항을 부과합니다. 누락된 사례도 개발자의 의도에 대해 아무것도 알려주지 않습니다. *보상 해킹*은 근본적인 목표가 달성되지 않은 채 평가 메커니즘을 악용하여 높은 점수를 얻는 것을 의미합니다. 공개 결과와 보유 결과 간의 격차는 조사를 수행해야 하는 이유입니다.

!!! analogy "일상 속 비유"
    수리된 가방을 들은 후 누군가는 손잡이를 잡고 빈 가방을 들어낸 다음, 바퀴를 굴려 로딩된 가방을 이동시킵니다. 두 가지 확인이 통과되었지만, 로딩된 가방을 들어올렸을 때 손잡이가 떨어집니다. 고객은 짐이 들어있는 상태로 가방을 들어올릴 수 있어야 합리적으로 기대합니다. 해당 조합은 확인에 포함되어야 합니다. 나사의 색상은 손잡이의 강도에 아무런 영향을 미치지 않습니다.

`md_protocols/` 디렉터리에 수정 사항과 실제 결과를 인수 로그에 추가하고, 간단한 요약문을 제공하세요. 새 세션을 열 필요가 있을 때 이 짧은 메모가 도움이 됩니다. [문맥에 무엇을 유지할지](#agent-context) · [검증된 결과를 어떻게 기록할지](#agent-work-journal)
