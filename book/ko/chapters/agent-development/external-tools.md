# 에이전트가 외부 서비스를 사용할 때 {#agent-external-tools}

`orders.py`를 사용하면 로컬 명령을 실행하여 매장을 확인할 수 있습니다. 이제 지원팀이 에이전트를 각 담당자가 할당된 매장만 접근할 수 있는 주문 서비스에 연결하도록 요청한다고 가정해 봅시다. 에이전트에게 조회 도구를 제공하기 전에, 특정 담당자의 이름으로 수행된 호출에서 반환될 주문이 누구 것인지 먼저 설정한 다음, 동일한 가상의 주문을 사용하여 조회하는 두 가지 방식을 비교합니다. [담당자가 접근할 수 있는 매장은 무엇인가?](#agent-tool-identity) · [어떤 조회 도구가 작업에 적합한가?](#agent-tool-evals)

## 서비스는 누구의 주문을 읽을 수 있는지 어떻게 판단할까요? {#agent-tool-identity}

예시를 확장합니다. 담당자가 로그인하면 애플리케이션이 액세스 서비스로부터 허용된 매장 목록을 받습니다. Passage의 담당자가 A-17을 요청하면 에이전트는 `find_order(store="passage", number="A-17")`을 제안합니다. 인수가 `depot` 이라고 하면 어떤 권한이 요청을 관리할까요?

```text
담당자 → 애플리케이션이 신원과 접근 가능한 매장 확인
모델   → 도구 이름과 인수 제안
         도구 처리기가 매장과 요청한 작업 확인
         ├─ 허용 → 읽기 권한으로 주문 서비스 호출
         └─ 거부 → 다른 매장의 주문을 공개하지 않고 거절
```

한 가지 방법은 작업 환경과 서비스 사이에 신뢰할 수 있는 중개 구성 요소를 두는 것입니다. 이 구성 요소는 인증된 세션에서 사용자 신원을 확인합니다. 에이전트가 제안한 스크립트가 실행되는 프로세스 밖에서 서비스 인증 정보를 보관하거나 받아 오고, 필요한 서비스로의 연결을 허용합니다. 요청을 받는 서비스는 토큰의 대상과 허용된 작업을 확인합니다. MCP에서 OAuth를 사용하면 토큰은 요청을 받는 서버에 연결됩니다. 그 뒤 다른 API를 호출하려면 해당 API에서 유효한 인증 정보가 필요합니다. 기록에는 작업 ID와 접근 허용 여부만 남기면 됩니다. [MCP 권한 부여](https://modelcontextprotocol.io/specification/latest/basic/authorization)

**테스트 데이터를 이용한 인수 검사.** Passage에만 접근할 수 있는 담당자 계정으로 요청 세 가지를 시험하세요. `passage / A-17`은 ‘발송 완료’를 반환해야 합니다. `depot / A-17`은 해당 주문의 세부 정보를 하나라도 반환하기 전에 거부해야 합니다. 읽기 전용 권한으로 상태 변경을 시도할 때도 요청을 거부하고 원본 기록을 보존해야 합니다. 이렇게 계정 연동을 확인합니다. 로컬 예제인 `orders.py`에서는 담당자가 두 매장에 모두 접근할 수 있습니다.

## 두 조회 도구 비교하기 {#agent-tool-evals}

**시작하기 전에** 파이썬 3과 원래 주문 세 건이 들어 있는 [orders.py](#agent-order-example)를 준비하세요. 출력되는 각 쌍에는 결과와 호출 횟수가 들어 있습니다. 모든 페이지는 로컬에서 생성합니다.

어떤 행을 읽어도 되는지 정했으니 이제 에이전트가 그 데이터를 얼마나 쉽게 활용할 수 있을지 살펴봅시다. 담당자에게 필요한 것은 주문 한 건의 상태입니다. `list_orders`는 선택한 매장의 주문을 한 번에 한 행씩 반환하고 다음 페이지의 위치를 알려 줍니다. `find_order`는 매장과 함께 주문 번호도 받습니다. 둘 다 읽기 전용이고 허용된 매장만 조회할 수 있습니다. 이 작업에는 어느 인터페이스가 더 적합할까요?

`compare_tools.py`를 작동하는 `orders.py` 옆에 저장하세요. 이는 로컬에서 도구 응답을 시뮬레이션합니다. 페이지 크기가 하나이므로 3개의 기록에서도 페이지네이션이 표시됩니다. 이 스크립트는 에이전트가 매칭을 찾거나 마지막 페이지에 도달할 때까지 페이지를 스캔했을 때 받을 수 있는 내용을 보여줍니다.

```python
from orders import ORDERS, find_status, number_key


def list_orders(store, offset, page_size=1):
    if page_size < 1:
        raise ValueError("page_size must be positive")
    rows = [(number, status) for shop, number, status in ORDERS if shop == store]
    end = offset + page_size
    page = rows[offset:end]
    next_page = end if end < len(rows) else None
    return page, next_page


def find_order(store, number):
    return find_status(ORDERS, store, number)


def scan(store, number):
    offset = 0
    calls = 0
    while offset is not None:
        page, offset = list_orders(store, offset)
        calls += 1
        for raw_number, status in page:
            if number_key(raw_number) == number_key(number):
                return status, calls
    return None, calls


for shop, number in [("depot", "b-04"), ("passage", "B-04"), ("passage", " a-17 ")]:
    status, calls = scan(shop, number)
    direct = find_order(shop, number)
    print(shop, repr(number), (status, calls), (direct, 1))
```

`python3 compare_tools.py` 실행하세요. 첫 번째 튜플은 리스트 기반 답변과 호출 횟수를, 두 번째는 직접 조회에 대한 동일한 측정값을 보여줍니다.

| 쿼리 | 예상 답변 | `list_orders` 호출 | `find_order` 호출 |
| --- | --- | ---: | ---: |
| `depot / b-04` | 포장 중 | 2 | 1 |
| `passage / B-04` | 주문 부재 (`None`) | 1 | 1 |
| `passage / ' a-17 '` | 발송 완료 | 1 | 1 |

**무엇을 측정했나요?** 두 도구 모두 세 건의 정답을 반환합니다. 첫 시나리오에서 목록에는 조회 대상이 아닌 A-17도 나옵니다. 주문이 없다고 확정하려면 목록의 마지막 페이지까지 읽어야 합니다. 복사본에서 페이지 크기와 레코드 수를 바꿔 보세요. 호출 횟수는 줄어도 불필요한 데이터는 늘어날 수 있습니다. 두 번째 실행에서는 `page_size=2`로 `list_orders`의 정의를 바꿉니다. 슬라이스의 끝과 다음 페이지의 시작에 모두 `end`를 씁니다. 이제 `depot / b-04`를 조회할 때 목록을 두 번이 아니라 한 번만 호출합니다.

**실제 에이전트가 필요한 부분은 무엇일까요?** 스크립트로는 도구 호출 횟수를 셉니다. 에이전트끼리 비교할 때는 별도의 실험을 진행하세요.

1. 모델, 초기 문맥, 권한, 예상 결과 및 예산을 고정합니다. 한 그룹에는 목록 도구만 제공하고 다른 그룹에는 직접 조회만 제공합니다.
2. 두 그룹에 같은 요청을 줍니다. 존재하지 않는 주문 번호를 조회하는 요청과 매장이 명시되지 않아 되물어야 하는 요청도 포함하세요.
3. `md_protocols/20261211T130000Z-order-tools-eval.md`에 정답률, 호출 횟수와 재시도 횟수, 모델 사용량 보고서의 실제 입력 및 출력 토큰 수, 답변을 채택하기까지 걸린 시간을 기록하세요.

새로운 요청으로 도구 설명을 시험하세요. 어느 경로든 부여된 권한 안에서 정답을 내놓는다면 허용할 수 있습니다. [도구 평가 예시](https://www.anthropic.com/research/writing-tools-for-agents)

!!! analogy "일상 속 비유"
    외투 보관소에서 보관 목록을 한 장씩 읽을 수도 있고, 보관증을 보여 주며 어느 옷걸이에 걸려 있는지 물을 수도 있습니다. 외투 한 벌을 찾을 때는 보관증이 편리합니다. 보관 중인 옷을 전부 세려면 목록이 필요합니다. 방문 목적을 알아야 두 방법을 비교할 수 있습니다.
