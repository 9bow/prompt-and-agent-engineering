# 에이전트와 함께 개발할 때 확인할 사항 {#agent-practice-checklist}

가장 최근에 마친 작업을 떠올려 보세요. 명령어, 코드 변경 내역, 테스트 기록에서 각 항목을 실천한 근거를 찾아보세요. ‘꾸준히 실천함’을 고르기 전에는 같은 방식을 적용할 만한 최근 작업 몇 건도 함께 확인하세요. 각 항목은 <span data-rating="regular">꾸준히 실천함</span>, <span data-rating="sometimes">가끔 실천함</span>, <span data-rating="next">도입할 만함</span>, <span data-rating="unneeded">아직 필요 없음</span> 중 하나로 평가합니다.

| 내 작업에서 무엇을 확인할 수 있나요? | 관련 내용 | 나의 평가 |
| --- | --- | --- |
| **접근 방식 선택**{data-practice="agent-method-fit"} 처음 코드를 고치기 전에 어디서 시작할지 설명할 수 있었다. 알려진 결함을 재현할 방법이 있었다. 새 기능에 관한 결정이 필요할 때는 책임자와 함께 규칙과 예시를 `md_specs/`의 마크다운 명세서에 기록했다. | [접근 방식 선택](#agent-method-fit) · [명세서 예시](#agent-spec-example) | |
| **세션 시작**{data-practice="agent-repo-instructions"} 새 에이전트가 `AGENTS.md`에서 프로젝트 규칙을 찾고 `S.MD`의 안내 프롬프트로 어떤 파일부터 읽을지 정했다. 이전 대화를 다시 설명하지 않고 작업을 맡길 수 있었다. | [프로젝트 규칙](#agent-repo-instructions) · [안내 프롬프트](#agent-session-warmup) | |
| **환경과 권한**{data-practice="agent-harness-design"} 에이전트가 변경 사항을 검사할 때 실행할 수 있는 명령어와 접근할 수 있는 데이터를 안다. 예를 들어 가상의 주문 기록과 파일 읽기 및 테스트 실행 권한으로 주문 조회를 검증할 수 있다. | [프로젝트 환경](#agent-harness-design) · [허용된 작업](#agent-action-permissions) | |
| **문맥 예산**{data-practice="agent-context-window"} 문제를 진단하는 데 도움이 된 파일과 로그의 해당 줄을 짚어 낼 수 있다. 후속 요청에서는 관련 부분과 전체 로그의 경로를 에이전트에게 준다. | [문맥에 포함할 내용](#agent-context-window) · [작업 전체의 비용](#agent-context-cost) | |
| **인수 검사**{data-practice="agent-order-criteria"} 사용자가 쓰는 방식으로 결과를 확인했다. 버그를 수정했다면 수정 전에는 실패하고 수정 후에는 통과하는 테스트가 있다. | [담당자가 보는 화면 확인](#agent-order-criteria) · [수정 전후 테스트](#agent-independent-verification) | |
| **인수인계**{data-practice="agent-work-journal"} 에이전트가 사용 한도에 도달해도 다른 에이전트가 `md_protocols/`에서 시각이 적힌 마크다운 기록을 찾을 수 있다. 기록에 있는 코드 버전, 마지막 명령어, 관찰 결과, 다음 단계를 바탕으로 검사를 반복할 수 있다. | [세션 기록](#agent-work-journal) · [작업 재개](#agent-resume-journal) | |
| **독립적인 리뷰**{data-practice="agent-review-input"} 위험이 큰 변경은 다른 에이전트가 구체적인 실패 시나리오를 점검하고 `md_reviews/`에 마크다운 보고서를 남겼다. 보고서를 바탕으로 문제를 재현하고 수정 결과를 확인할 수 있다. | [검토자에게 작업 설명하기](#agent-review-input) · [검토 관점 정하기](#agent-review-example) | |
| **중복 관리**{data-practice="agent-entropy-routine"} 내가 바꾼 규칙을 코드의 다른 곳에서도 구현하는지 확인했다. 일회성 스크립트를 합쳤다면 새 테스트 모음이 기존 사례를 모두 검사한다는 근거를 제시할 수 있다. | [중복 찾기](#agent-entropy-signals) · [일회성 스크립트로 하네스 만들기](#agent-harness-growth) | |
| **다음 단계로 넘어갈 준비**{data-practice="agent-increment-readiness"} 새 시나리오를 처음부터 끝까지 확인하고 기존 검사를 다시 실행했다. 규칙이 합의한 모듈에 그대로 있는지도 확인했다. | [언제 멈출 것인가](#agent-entropy-routine) · [인수 검사 자체를 테스트하기](#agent-independent-verification) | |
| **반복 가능한 절차**{data-practice="agent-skill-authoring"} 매번 처음부터 설명하던 검사 절차를 `SKILL.md`에 스킬로 작성했다. 새 세션에서 에이전트가 지침을 찾아 검사를 실행하고 예상한 결과를 얻었다. | [스킬 작성하기](#agent-skill-authoring) · [효과 평가하기](#agent-workflow-eval) | |

다음 작업에서는 구체적인 지연이나 실수를 막을 수 있었을 개선점 하나를 골라 보세요. 예를 들어 Codex의 사용 한도에 도달해 Claude Code로 조사 과정을 되짚는 데 30분이 걸렸다고 합시다. 먼저 인수인계 기록을 남겨 보세요. 다음에는 새 에이전트가 그 기록만 보고 첫 시도에 마지막 검사를 재현할 수 있는지 확인하세요.
