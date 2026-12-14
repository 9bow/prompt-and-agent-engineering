# 검사 절차를 언제 스킬로 만들까요? {#agent-skills}

한 번만 검사할 때는 명령어 하나로 충분합니다. 여러 작업에서 같은 절차를 반복한다면 **스킬(skill)**로 묶고 언제 사용하며 어떤 결과를 제시해야 하는지 적어 두세요. 앞에서 이미 [주문 조회 테스트 다섯 개를 자동화했습니다](#agent-regression-suite).

## SKILL.md에 포함해야 할 내용 {#agent-skill-authoring}

**시작 전.** 먼저 `python3 -m unittest -v test_orders`로 [5개의 테스트](#agent-regression-suite)를 실행하세요. 수동으로 절차를 따를 수도 있습니다. 자동 발견을 확인하려면 스킬을 지원하는 클라이언트를 사용하세요.

`check-orders`라는 스킬을 예로 들어 보겠습니다. Agent Skills 형식에서 스킬은 디렉터리 하나와 `SKILL.md` 파일, 몇 가지 메타데이터로 구성됩니다. `name` 값은 디렉터리 이름과 같아야 합니다. 에이전트 클라이언트는 `description`을 읽고 이 스킬이 어떤 작업에 맞는지 판단합니다. 같은 디렉터리에 예시나 참고 자료, 스크립트를 둘 수도 있습니다. 다음 파일을 본 실습의 `orders.py`, `test_orders.py`와 함께 사용해 보세요.

```markdown
---
name: check-orders
description: 매장 필터링, 주문 번호 비교, 주문이 없을 때의 처리를 변경하면 주문 조회를 검사합니다.
---

1. orders.py와 test_orders.py가 있는 디렉터리에서 python3 -m unittest -v test_orders를 실행하세요.
2. 모든 테스트를 통과해도 다음 명령 세 개를 실행하세요.
   python3 orders.py --store depot --number A-17
   python3 orders.py --store passage --number A-17
   python3 orders.py --store passage --number B-04
3. md_protocols/의 마크다운 세션 기록에 테스트 수와 결과를 적으세요.
   명령별 출력과 종료 코드를 기록하세요. 아래 기댓값과 순서대로 비교하세요.
   “수령 준비 완료” (0), “발송 완료” (0), “주문을 찾을 수 없음” (1).
   출력이나 종료 코드 중 하나라도 다르면 검사 실패로 표시하세요.
   다른 테스트가 실패했다면 그 테스트의 입력값으로도 명령을 다시 실행하세요.
```

"변경 후 두 매장을 확인" 규칙은 프로젝트 전체에 적용됩니다. `check-orders` 스킬은 명령 실행 시점, 순서 및 결과 확인 방법을 지정합니다. 도구가 명령을 실행하며, 여기서는 로컬 Python이면 충분합니다. 외부 도구를 사용하려면 MCP를 통해 클라이언트에 연결할 수 있습니다. [MCP 작동 방식](#60-mcp) · [에이전트 스킬 명세서](https://agentskills.io/specification)

```{.text .ascii-diagram role="img" aria-label="하네스 내에서 프로젝트 규칙과 스킬 지침은 행동 선택을 안내합니다. 로컬 명령과 MCP를 통해 연결된 도구는 행동의 두 가지 방식입니다."}
                에이전트 하네스

   AGENTS.md                       SKILL.md
   모든 작업에                     주문 조회
   적용할 규칙                     검사 절차
         |                              |
         +--------------+---------------+
                        v
                    도구 선택
                 /             \
  로컬 명령어                   외부 도구
  python3 -m unittest           필요하면 MCP로 연결
```

## Claude Code에서 스킬 사용 {#agent-skill-discovery}

로컬 **Claude Code** 세션에서 `check-orders`를 테스트하려면 `.claude/skills/check-orders/SKILL.md`에 파일을 배치한 후 클라이언트에서 프로젝트를 엽니다. 조회를 변경한 후 `/check-orders`로 스킬을 호출합니다. 에이전트가 자체적으로 스킬을 선택할 때 설명이 중요합니다. 내일 다른 클라이언트에서 작업을 이어받을 경우 `/check-orders`가 누락되어 있을 수 있습니다. 이 작업에서는 에이전트에게 `SKILL.md`의 경로를 제공하고 단계를 따르도록 요청합니다. 정기적으로 사용하려면 해당 클라이언트가 프로젝트 스킬을 발견하는 위치를 확인하세요. [Claude Code의 스킬](https://code.claude.com/docs/en/skills)

점진적 로딩을 사용하면 클라이언트가 처음에 이름과 짧은 설명의 카탈로그를 노출합니다. 스킬이 선택되면 주요 지침을 제공합니다. 에이전트는 필요에 따라 지원 파일을 읽으므로 수십 개의 긴 절차가 각 작업마다 문맥 창을 채우지 않습니다. 실행은 사용 가능한 도구, 권한, 설치된 환경에 의존합니다. 테스트 데이터가 이용 불가능한 경우 확인해야 할 사례를 명시합니다. [연습용 테스트](#agent-regression-suite) · [클라이언트에 스킬 지원 추가](https://agentskills.io/client-implementation/adding-skills-support)

```text
사용 가능한 스킬 설명 → 작업에 맞는가?
                        ├─ 예 → SKILL.md 열기 → 필요한 자료 읽기 → 결과 검증
                        └─ 아니요 → 평소대로 작업 처리
```

| 스킬 확인에 사용된 요청 | 예상 동작 |
| --- | --- |
| “조회 기능을 바꾼 뒤 두 매장에서 같은 번호를 조회해 보세요.” | 절차에 따라 두 주문의 상태와 주문이 없을 때의 결과를 보고합니다. |
| "나는 쉼표를 고쳤습니다. 변경된 내용을 보여주세요." | 변경 사항을 보여줍니다. 프로젝트 규칙이나 요청에 따라 전체 주문 검사를 실행합니다. |
| “‘수령 준비 완료’라는 상태는 무엇을 의미하는가?” | 상태를 설명합니다. 요청은 조회 변경이나 테스트를 요구하지 않습니다. |

## 스킬 업데이트 전 확인 사항 {#agent-skill-provenance}

`check-orders` 작성자가 명령을 `SKILL.md`에서 `scripts/check_orders.py`로 이동한다고 가정합니다. 메뉴 이름은 그대로 유지됩니다. 새 코드는 클라이언트가 허용할 때만 실행되며, 해당 스크립트를 호출하는 명령을 수행합니다.

1. 설치된 사본의 저장소와 검토된 리비전을 식별합니다. 스크립트와 의존성을 포함한 전체 스킬 디렉터리를 제안된 리비전과 비교합니다. 리비전을 고정하면 선택이 재현 가능해집니다. 신뢰할 수 있는 소스의 값과 모든 해시를 비교합니다.
2. 변경된 명령을 읽습니다. 단순 조회가 갑자기 네트워크 라이브러리, 프로덕션 인증 정보, 또는 주문 편집 권한이 필요하면, 해당 접근 권한이 필요한 합의된 작업을 결정합니다. 새 패키지의 출처와 설치 내용을 확인합니다. 모델 제안과 일치하는 이름만으로는 충분하지 않습니다.
3. 운영 환경의 인증 정보 없이 실습 디렉터리에서 가상 주문으로 업데이트를 시험해 보세요. 스킬 버전과 두 매장의 응답을 `md_protocols/`의 스킬 업데이트용 마크다운 기록에 남기세요. MCP 서버도 마찬가지로 출처와 버전, 실제 시작 명령을 확인하세요. [권한을 확인하는 곳](#agent-tool-identity) · [Agent Skills 디렉터리의 구성](https://agentskills.io/specification)

## Codex 지침 파일 참고 자료 {#agent-instruction-discovery}

**S.에 주의하세요.** 코덱스는 기본적으로 `AGENTS.md`를 찾습니다. 기존 `AGENT.md` 이름을 지원하려면 `project_doc_fallback_filenames = ["AGENT.md"]`를 구성하세요. 같은 디렉터리에서 표준 이름이 우선순위를 가집니다. 다른 클라이언트에 대한 발견 규칙은 별도로 확인하세요. [코덱스의 프로젝트 지시 사항](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

Git 프로젝트에서 Codex는 Codex 디렉터리 (보통 `~/.codex`)에서 개인 지시 사항으로 시작하여 프로젝트 루트에서 작업 디렉터리로 내려가며 파일을 읽습니다. 더 가까운 파일은 일반적인 지시 사항을 정제합니다. 각 디렉터리당 최대 하나의 파일만 처리되며, `AGENTS.override.md`가 `AGENTS.md`보다 우선순위를 가집니다. 더 큰 프로젝트에서는 `services/import/AGENTS.md`에 특정 규칙을 가져올 수 있습니다. 루트에서 시작하는 것은 자동으로 해당 중첩 파일을 시작 체인에 포함시키지 않습니다. `services/import`에서 새 세션을 시작하고 읽은 지시 사항과 테스트 명령을 나열하도록 요청하세요. [지시 사항 발견 순서](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
