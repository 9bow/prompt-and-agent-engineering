# 수동 점검을 테스트로 전환하기 {#agent-script-workshop}

**시작 전.** 터미널에서 작업 중인 `orders.py`가 있는 디렉터리로 이동합니다. Python 3에는 `unittest`가 포함되어 있습니다. [전통 스크립트와 비교](#agent-script-inventory)를 위해만 `sh`를 사용하세요.

두 매장 모두에서 A-17을 점검했습니다. 다음 편집 후 새 세션의 담당자나 에이전트는 동일한 명령과 예상 상태를 필요로 합니다. 프로젝트 루트에서 실행할 수 있는 점검으로 전환하세요.

## 하나의 파일에 네 가지 경우 {#agent-script-parity}

아래 `test_orders.py`를 작업 중인 [orders.py](#agent-order-example) 옆에 저장한 후 해당 디렉터리에서 `python3 -m unittest -v test_orders`를 실행합니다. 각 테스트는 담당자의 실제 명령을 실행합니다. 모두 `check_lookup`을 사용하여 결과를 점검하며, 각자의 매장, 번호, 기대치를 제공합니다. `orders.py`에서 1번 종료 코드가 나오면 주문이 누락된 것으로 간주됩니다. 프로그램이 해당 코드를 반환하고 "주문을 찾을 수 없음"을 출력하면 테스트가 통과합니다.

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "수령 준비 완료", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "발송 완료", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "포장 중", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "주문을 찾을 수 없음", 1)
```

작업 버전에서 네 가지 테스트가 모두 통과합니다. 원래 버그로 인해 두 테스트가 실패합니다. Passage는 A-17에 대해 다른 매장의 상태를 가져오고, B-04는 선택된 매장 외부에서 발견됩니다. 다음 장에서 [이러한 검사를 프로젝트 하네스의 일부로 만드세요](#agent-harness-growth).

!!! analogy "일상 속 비유"
    호텔 잠금 장치를 교체한 후 두 개의 카드 키를 시도합니다. 손님의 카드로 문이 열려야 하며, 이웃 손님의 카드로는 문이 잠겨 있어야 합니다. 첫 번째 카드만 시도하면 모든 사람이 열 수 있는 잠금을 놓칠 수 있습니다. 조회 테스트에서 B-04는 Depot에서 발견되어야 하며, Passage에서는 "주문을 찾을 수 없음"을 생성해야 합니다.

## 프로젝트에 이미 일회성 스크립트가 있는 경우 {#agent-script-inventory}

이 예제는 POSIX `sh` 셸을 사용합니다. 지원팀이 지난 한 달 동안 Depot과 Passage에 대해 별도의 검사를 작성했다고 가정합니다. 위의 첫 두 테스트와 비교하세요.

여기 작업 디렉터리의 두 스크립트가 있습니다. `orders.py` 옆에 저장하세요. 첫 번째 스크립트인 `check-depot.sh`는 소문자로 입력된 숫자와 그 주위의 공백을 확인합니다.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "수령 준비 완료" ]
```

두 번째 스크립트 `check-passage.sh`는 다른 매장을 확인합니다.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "발송 완료" ]
```

`sh check-depot.sh`를 실행한 후 즉시 `echo $?`를 확인하세요. `check-passage.sh`에 대해서도 반복하세요. 작동하는 버전에서는 두 확인 모두 침묵하며 코드 0으로 종료됩니다. 조회가 주문 번호만 비교할 경우 Depot 확인은 여전히 통과하고 Passage 확인은 1을 반환합니다.

기존 스크립트는 동일한 명령을 다른 데이터로 실행합니다. `test_orders.py`에서 `check_lookup`은 공유 호출을 처리합니다. 두 개의 별도 테스트는 원래 기대치를 보존합니다. 두 개 더는 저장된 데이터의 공백과 선택된 매장의 누락을 다룹니다.

**불필요한 공백 검사.** `$(...)` 명령 치환을 쓰면 `sh`는 끝의 줄 바꿈만 없애고 공백은 그대로 둡니다. 이 출력에서는 파이썬의 `rstrip("\n")`도 같은 역할을 합니다. `orders.py` 사본에서 `print(status)`를 `print("  " + status + "  ")`로 바꿔 보세요. Depot 스크립트는 종료 코드 1을 반환하고 통합 테스트 모음에서는 상태 검사 세 개가 실패합니다. `strip()`을 쓰면 이 결함을 놓칩니다. 다음 단계로 넘어가기 전에 정상 작동하던 버전으로 되돌리세요.

스크립트를 교체하기 전에 알려진 결함이 있는 버전까지 동일한 데이터에 대해 기존 및 새 검사를 실행한 후 결과를 비교하여 CI와 다른 호출자를 공통 명령으로 전환하세요.
