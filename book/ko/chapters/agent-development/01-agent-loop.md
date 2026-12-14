# 제4부. 에이전트를 활용한 소프트웨어 개발 {#agent-development}

**제4부 실습 환경.** 빈 디렉터리를 만드세요. 편집기와 터미널, 표준 라이브러리가 포함된 파이썬 3이 필요합니다. `python3 --version`으로 버전을 확인하세요. 파이썬 함수를 읽고 파일이 있는 디렉터리에서 명령을 실행할 수 있으면 됩니다. 먼저 [orders.py](#agent-order-example)를 저장한 뒤 [테스트](#agent-script-parity)를 추가하세요. 주문 조회는 직접 확인해도 됩니다.

여러분은 같은 체인의 두 매장인 Depot와 Passage의 주문 조회 기능을 관리합니다. Passage 담당자가 지원 티켓을 보냈습니다. “A-17을 조회했더니 화면에는 ‘수령 준비 완료’라고 뜨는데 고객은 발송 알림을 받았다고 합니다.” 지원팀이 기록을 확인해 보니 Passage의 A-17은 이미 발송됐습니다. Depot에는 **번호가 같은 다른 주문**이 있고 이 주문은 수령할 준비가 됐습니다. 이제 제보 내용과 두 주문의 실제 상태를 알고 있습니다. 무엇부터 확인하시겠습니까?

실제 프로젝트에 적용하려면 [에이전트 하네스](#agent-harness)와 [디렉터리 구조](#agent-project-records)부터 살펴보세요. 첫 변경 후에는 [다음 단계로 넘어갈지](#agent-entropy-routine) 결정하세요. [체크리스트](#agent-practice-checklist)로 지금 일하는 방식을 점검해 보세요.

## 저장소에서 에이전트가 작동하는 방식 {#agent-loop}

수정을 맡기려면 [Claude Code](https://code.claude.com/docs/en/overview), [OpenCode](https://opencode.ai/docs/) 또는 다른 에이전트 클라이언트에서 실습 폴더를 여세요. 그 폴더 안에서 작업하고 로컬에서 파이썬을 실행할 수 있게 허용합니다. 가상 주문 세 건을 조회하는 실습은 오프라인에서 실행되며 매장 인증 정보나 운영 데이터베이스가 필요하지 않습니다. 원문에서는 예제 코드를 파이썬 3.12로 테스트했습니다.

여러분이 목표를 정하고 어떤 결과를 받아들일지 결정합니다. 모델은 조회 함수 찾기처럼 다음에 할 일을 제안합니다. 클라이언트는 권한을 확인하고 승인된 명령을 실행한 뒤 출력을 모델에 전달합니다. 모델은 그 결과를 바탕으로 다른 검사를 제안하거나, 여러분에게 질문하거나, 결과를 보고합니다. [모델이 도구를 호출하는 방식](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="모델이 다음 단계를 고릅니다. 클라이언트가 허용된 명령을 실행하고 그 출력을 모델에 돌려줍니다. 질문과 결과는 사용자에게 전달합니다."}
목표와 인수 기준
  |
  v
모델이 다음 단계 선택 <----------------------+
  |                                          |
  +--> 사용자에게 질문하거나 결과 보고       |
  |                                          |
  v                                          |
클라이언트가 권한 확인                       |
  |                                          |
  +--> 허용된 명령 실행 --> 출력 ------------+
```

## 주문 조회 오류를 직접 재현해 보기 {#agent-first-observation}

### 주문 목록과 정상 작동하는 orders.py {#agent-order-example}

<span id="agent-index-example"></span>

먼저 **정상 작동하는 버전**으로 올바른 결과를 확인하세요. 그런 다음 사본에서 한 줄을 바꿔 담당자가 겪은 문제를 재현합니다. `depot`과 `passage`는 담당자가 조회할 수 있는 두 매장의 코드입니다. 세 번째 주문 번호를 눈여겨보세요. 계산대에서 저장할 때 번호 앞뒤에 공백이 들어갔습니다.

| 매장 | 저장된 번호 | 상태 |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | 수령 준비 완료 |
| `passage` (Passage) | `A-17` | 발송 완료 |
| `depot` (Depot) | `" B-04 "` | 포장 중 |

아래 코드를 `orders.py`로 저장하세요. 명령줄에서 받은 매장 코드와 주문 번호를 `find_status`에 전달합니다. 이 함수는 주문 목록에서 두 값이 모두 일치하는 첫 번째 행을 찾아 상태를 반환합니다. 주문이 있으면 프로그램은 상태를 출력하고 종료 코드 0을 반환합니다. 주문이 없으면 “주문을 찾을 수 없음”을 출력하고 종료 코드 1을 반환합니다.

```python
import argparse

ORDERS = [
    ("depot", "A-17", "수령 준비 완료"),
    ("passage", "A-17", "발송 완료"),
    ("depot", " B-04 ", "포장 중"),
]


def number_key(text):
    return text.strip().casefold()


def find_status(orders, store, number):
    key = number_key(number)
    for order_store, order_number, status in orders:
        if order_store == store and number_key(order_number) == key:
            return status
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--store", required=True)
    parser.add_argument("--number", required=True)
    args = parser.parse_args()
    status = find_status(ORDERS, args.store, args.number)
    if status is None:
        print("주문을 찾을 수 없음")
        return 1
    print(status)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 버그를 찾고 수정 결과 검증하기 {#agent-first-run}

작업 사본의 `orders.py`에서 조회 조건 중 `order_store == store and` 부분만 지우세요. 에이전트에게 담당자의 요청을 다음과 같이 전달합니다.

> Passage의 주문 A-17은 발송됐는데 조회하면 ‘수령 준비 완료’라고 나옵니다. 문제를 재현하고 조회 기능을 고쳐 주세요. 수정 전후에 두 매장에 대해 실행한 명령어와 실제 결과를 마크다운 기록 `md_protocols/20261210T101500Z-order-status-claude.md`에 남기세요. 원본 주문 기록은 그대로 보존하세요.

수정 전과 후에 아래 두 명령을 각각 실행하세요. 에이전트를 사용하지 않고 직접 실행해도 됩니다.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

수정 전에는 두 매장 모두 첫 번째 행에서 번호가 일치합니다. 두 명령 모두 ‘수령 준비 완료’를 출력하고 종료 코드 0을 반환합니다. 한 레코드에서 매장과 번호가 모두 일치하도록 고쳐야 합니다. 위의 정상 버전과 변경 내용을 비교하세요. Depot에서는 여전히 ‘수령 준비 완료’가, Passage에서는 이제 ‘발송 완료’가 표시되어야 합니다. 두 명령을 다시 실행하고 에이전트의 결과를 표와 대조하세요. Bash에서 `echo $?`를 실행하면 직전 명령의 종료 코드가 표시됩니다.

## 에이전트가 계속 코드를 고쳐도 버그가 사라지지 않을 때 {#agent-debug-hypotheses}

이제 서비스에 웹 입력 폼이 있다고 합시다. Passage의 A-17을 명령줄에서 조회하면 ‘발송 완료’인데 담당자 화면에는 여전히 ‘수령 준비 완료’가 표시됩니다. 에이전트는 `find_status`를 다시 작성하자고 합니다. 이미 두 가지 원인을 짐작할 수 있습니다. 폼이 잘못된 매장 코드를 보냈거나 이전 결과를 계속 표시했을 수 있습니다. 조회 코드를 또 고친다고 해서 둘 중 어느 쪽이 원인인지 알 수는 없습니다.

> 코드 수정은 잠시 멈춰 주세요. 테스트용 입력 폼에서 Passage를 선택하고 A-17을 입력하세요. 같은 요청에 대해 폼이 전송한 매장 코드, API가 반환한 상태, 화면에 표시된 상태를 `md_protocols/`의 마크다운 세션 기록에 남겨 주세요.

요청에 `passage`가 들어 있고 응답은 ‘발송 완료’라고 합시다. 화면에 ‘수령 준비 완료’가 보이면 에이전트에게 입력 폼이 그 응답을 어떻게 처리하는지 추적해 달라고 하세요. 요청에 이미 `depot`가 들어 있다면 선택한 매장이 어떻게 요청에 담기는지부터 확인하세요. 에이전트가 터미널만 쓸 수 있다면 테스트용 브라우저에서 직접 요청과 응답을 캡처할 수 있습니다. 확인하기 전까지 원인은 미정입니다. 수정한 뒤에는 담당자가 폼에서 한 작업을 그대로 반복하세요.

이 사례에서는 지원팀이 담당자 화면에 어떤 결과가 나와야 하는지 이미 알고 있습니다. 선택한 매장에 주문이 없을 때 화면에 무슨 문구를 표시할지 아직 정하지 않았다면 무엇부터 해야 할까요? [접근 방식 선택하기](#agent-methods)
