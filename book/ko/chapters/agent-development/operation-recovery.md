# 응답을 받기 전에 실행이 멈췄다면 {#agent-recovery}

[작업 기록](#agent-work-journal)에서 명령어를 찾아 주문 조회를 다시 실행해 봤습니다. 이번에는 다른 요청을 생각해 봅시다. 고객이 상품을 더 오래 보관해 달라고 했고 담당자가 티켓 한 건을 만들도록 승인했습니다. 에이전트가 요청을 보낸 직후 연결이 끊겼습니다. 기록에는 요청을 보냈다는 내용만 있고 티켓 번호가 없습니다. 다른 에이전트에게 “마무리해 주세요”라고 하면 티켓이 하나 더 생길 수 있습니다. 첫 번째 요청을 어떻게 처리했는지 무엇으로 확인할까요?

모델의 문맥에는 에이전트가 현재 단계에서 본 내용이 담깁니다. 마크다운 기록을 읽으면 여러분과 새 에이전트는 담당자가 왜 연장을 요청했는지 알 수 있습니다. 서비스에 처리 결과를 확인하려면 프로그램에는 **재시작 후에도 남아 있는 작업 상태**가 필요합니다. 키와 매개변수, 마지막으로 확인한 결과가 여기에 해당합니다. 요청을 보내기 전에 키를 저장하고 재시작 후에도 접근할 수 있게 보관하세요. 예시에서는 데이터베이스 파일을 사용합니다. 프로세스가 끝날 때 작업 디렉터리가 사라질 수 있다면 밖에 저장하세요. [멱등성 키의 작동 방식](#tool-idempotency)

첫 실습에서 서비스는 티켓 `T17`을 만들었습니다. 그림에서 `X`는 응답이 유실된 지점을 표시합니다. 조회할 때 서비스가 티켓 생성 여부를 확인해 주지 못하면 결과는 여전히 미확인 상태입니다.

```{.text .ascii-diagram role="img" aria-label="클라이언트는 전송 전에 op-42를 저장합니다. 서비스는 T17을 생성하지만 응답이 분실됩니다. 재시작 후 클라이언트는 같은 키를 조회하고 확인을 저장합니다."}
클라이언트                  서비스
  |                            |
  | op-42 저장                 |
  |--- 생성 요청(op-42) ------>|
  |                            | T17
  |          X <--------- 응답 |
  |                            |
  | 재시작                     |
  |--- 조회 요청(op-42) ------>|
  |<----------- T17 -----------|
  | T17 저장                   |
```

## 두 번 실행하고 티켓은 하나만 만들기 {#agent-recovery-exercise}

**시작 전.** 새 디렉터리에서 `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`을 실행합니다. 버전 번호가 확인되면 해당 모듈이 사용 가능함을 의미합니다. 각 시나리오마다 별도의 디렉터리를 사용하여 고유한 저널로 시작되도록 합니다.

이 선택 실습은 SQLite 테이블과 트랜잭션에 익숙하면 이해하기 쉽습니다. 빈 디렉터리를 새로 만들고 `recover_ticket.py`를 저장하세요. 한 SQLite 데이터베이스는 애플리케이션 기록을, 다른 하나는 수령 창구의 서비스를 나타냅니다. 세션에서 처리할 요청의 ID는 `request-7`이고 대상 주문은 `passage / A-17`입니다. 외부 작업 키로 `op-42`를 저장합니다. 실제 시스템에서는 요청마다 서로 다른 키를 부여합니다.

이 예제는 ID `request-7`, `op-42`, `T17`을 고정합니다. 두 데이터베이스 모두 주문 매개변수를 저장하지 않습니다. `INSERT OR IGNORE`는 고유 키에 대한 중복 삽입을 방지하지만 매개변수가 일치하는지 확인하지는 않습니다. 서비스에서는 키와 함께 매개변수를 저장하고 다른 매개변수로 재사용을 거부합니다.

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("기록에 해당 작업이 없습니다.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print(f"서비스 응답이 유실되어 {operation} 작업의 결과를 확인해야 합니다.")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("아직 생성 여부를 확인하지 못했습니다.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print(f"서비스에서 티켓 {receipt[0]} 생성을 확인했습니다")
```

1. `python3 recover_ticket.py send`를 실행합니다. 스크립트는 두 트랜잭션을 모두 커밋하고 응답을 잃어버린 지점에서 예시용 종료 코드 75로 끝납니다. `session.db`에는 이 요청의 작업 키가 있고 결과 칸은 비어 있습니다. 티켓은 이미 `service.db`에 있습니다.
2. 같은 디렉터리에서 `python3 recover_ticket.py resume`을 실행합니다. 새 프로세스가 키를 읽고 서비스에 결과를 물어본 뒤 “서비스에서 티켓 T17 생성을 확인했습니다”라고 알려 줍니다. `resume`을 반복하세요. 티켓 번호는 그대로이고 티켓은 여전히 하나뿐입니다.
3. 빈 디렉터리에서 직접 `resume` 명령을 실행하며 동일한 스크립트를 지정합니다. "기록에 해당 작업이 없습니다."라는 메시지를 예상합니다. 프로그램은 저장된 키가 있는 요청만 보고합니다. 키는 존재하지만 서비스에서 결과를 확인할 수 없는 경우 해당 작업을 조정 중 상태로 두어야 합니다.
4. 다른 빈 디렉터리에 스크립트를 복사하세요. 최상위 코드에 `raise SystemExit(75)`를 추가합니다. 삽입할 위치는 `service = sqlite3.connect("service.db")` 바로 앞입니다. `send`를 실행하고 추가한 줄을 지운 다음 `resume`을 실행합니다. “아직 생성 여부를 확인하지 못했습니다”가 출력되고 종료 코드가 1이어야 합니다. 기록에는 키가 있지만 서비스에 티켓이 없습니다. 키만으로는 성공을 입증할 수 없습니다.

확인이 끝나면 “원본 기록을 관리하는 시스템이 op-42에 대해 T17을 반환했다”라고 `md_protocols/`의 마크다운 복구 기록에 덧붙이세요. 이제 담당자에게 티켓 번호를 알려 줄 수 있습니다. 고객이 나중에 현재 주문 상태까지 묻는다면 담당자의 권한으로 다시 조회하세요. 티켓을 만든 뒤 상태가 바뀌었을 수 있습니다.

!!! analogy "일상 속 비유"
    결제 직후 계산대의 영수증 용지가 떨어졌습니다. 계산원에게 거래 번호가 남아 있고 결제 시스템에는 결과가 남아 있습니다. 다음 계산원은 거래 번호로 결제를 확인하고 영수증을 출력합니다. “손님이 결제하러 왔다”라는 메모는 상황을 설명해 주지만 결제가 성공했는지, 다시 결제해도 되는지는 알려 주지 않습니다.
