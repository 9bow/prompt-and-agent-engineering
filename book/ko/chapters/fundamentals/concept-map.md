# 부록. 개념 지도 {#vi}

궁금한 용어나 해 보고 싶은 작업을 고르면 해당 절로 이동합니다.

!!! map-legend ""
    - **아키텍처**{.cat-arch}
    - **학습**{.cat-train}
    - **프롬프트 엔지니어링**{.cat-prompt}
    - **생성**{.cat-gen}
    - **품질과 안전**{.cat-quality}
    - **RAG 및 데이터**{.cat-rag}
    - **최신 모델 기능**{.cat-modern}
    - **서비스 운영과 평가**{.cat-prod}

!!! concept-group cat-arch "모델 아키텍처"
    - [1. 트랜스포머](#1-transformer)
    - [2. 토큰/서브워드](#2-token-subword)
    - [3. 토크나이저](#3-tokenizer-tokenization)
    - [4. BPE](#4-bpe-byte-pair-encoding)
    - [5. BOS / EOS / PAD](#5-bos-eos-pad-tokens)
    - [6. 임베딩](#6-embedding)
    - [7. 위치 인코딩](#7-positional-encoding)
    - [8. 어텐션](#8-attention-self-attention)
    - [9. 멀티 헤드 어텐션](#9-multi-head-attention)
    - [10. KV 캐시](#10-kv-cache)
    - [11. 문맥 창](#11-context-window)
    - [12. 펄플렉서티](#12-perplexity)
    - [로짓과 소프트맥스](#logits)

!!! concept-group cat-gen "생성 및 추론"
    - [13. 추론](#13-inference)
    - [14. 프리필 / 디코드](#14-prefill-decode-phases)
    - [15. 지연 시간 / TTFT](#15-latency-ttft-time-to-first-token)
    - [16. 처리량](#16-throughput-tokenssec)
    - [17. 배치 / 연속 배치](#17-batch-size-continuous-batching)
    - [18. 추측 디코딩](#18-speculative-decoding)
    - [19. 빔 탐색](#19-beam-search)
    - [20. 토큰 확률](#20-token-probability-log-probability)
    - [샘플링](#sampling)

!!! concept-group cat-train "학습 및 적응"
    - [사전 학습 및 손실 함수](#pretraining-next-token)
    - [21. 지시 미세조정](#21-instruction-tuning-instruction-following)
    - [22. RLHF / DPO / PPO](#22-rlhf-dpo-ppo)
    - [23. 미세조정 / LoRA](#23-fine-tuning-lora-qlora)
    - [24. 양자화](#24-quantization-gguf-gptq-awq-exl2)
    - [25. 지식 증류](#25-distillation)
    - [26. MoE](#26-mixture-of-experts-moe)
    - [27. 치명적 망각](#27-catastrophic-forgetting)
    - [28. 과적합 / 과소적합](#28-overfitting-underfitting)
    - [29. 벤치마크](#29-benchmark-mmlu-humaneval-gsm8k)
    - [29a. 학습 데이터](#29a-training-data)

!!! concept-group cat-prompt "프롬프트 엔지니어링 실습"
    - [작업 정의 및 인수 기준](#task-acceptance)
    - [메시지 역할 및 신뢰 경계](#messages-trust)
    - [30. 프롬프트 템플릿](#30-prompt-template-chat-template)
    - [31. 시스템 프롬프트](#31-system-prompt)
    - [32. 퓨샷/제로샷](#32-few-shot-zero-shot-one-shot)
    - [33. 문맥 내 학습](#33-in-context-learning-icl)
    - [34. 사고 과정](#34-chain-of-thought-cot)
    - [34a. 프롬프팅 기법](#34a-advanced-prompting)
    - [35. 멀티턴](#35-multi-turn-single-turn)
    - [35a. 대화 문맥 관리](#35a-context-management)
    - [36. 토큰/속도 제한](#36-token-limit-rate-limit)
    - [37. 프롬프트 캐싱](#37-prompt-caching)

!!! concept-group cat-quality "품질과 안전"
    - [38. 환각](#38-hallucination)
    - [39. 근거 연결](#39-grounding)
    - [42. 구조화된 출력](#42-structured-output)
    - [멱등성이 있는 도구 호출](#tool-idempotency)
    - [43. 도구 사용](#43-tool-use-function-calling)
    - [44. 에이전트 워크플로](#44-agentic-workflow)
    - [45. 스캐폴드와 오케스트레이션](#45-scaffold-orchestration)
    - [46. 정렬](#46-alignment)
    - [47. 가드레일](#47-guardrails)
    - [48. 안전 필터](#48-safety-filter-content-moderation)
    - [49. 프롬프트 주입](#49-prompt-injection)
    - [50. 탈옥](#50-jailbreak)
    - [50a. 개인정보 보호 및 데이터 유출](#50a-data-privacy)

!!! concept-group cat-rag "RAG와 데이터"
    - [RAG 답변 진단 및 인용문 확인](#rag-evidence)
    - [40. RAG](#40-rag-retrieval-augmented-generation)
    - [41. 청킹](#41-chunking)
    - [41a. 검색을 위한 임베딩](#41a-embedding-models-vector-db)
    - [41b. 재순위화와 하이브리드 검색](#41b-reranking)
    - [문서 버전 및 접근 권한](#rag-document-lifecycle)
    - [문맥 창](#11-context-window)
    - [54. 긴 입력의 중간에 있는 정보를 놓치는 현상](#54-lost-in-middle)

!!! concept-group cat-modern "최신 모델의 기능"
    - [51. 추론 모델](#51-reasoning-models)
    - [52. 멀티모달 모델](#52-multimodal)
    - [60. MCP](#60-mcp)

!!! concept-group cat-prod "서비스 운영과 평가"
    - [평가 자체 점검](#eval-verifier-quality)
    - [프롬프트 쌍 비교](#eval-paired-holdout)
    - [확률 보정과 사람의 검토](#calibration-abstention)
    - [관측 가능성과 추적](#observability-trace)
    - [53. 평가](#53-evals)
    - [55. 프롬프트 체인](#55-prompt-chaining)
    - [56. 토큰 경제학](#56-token-economics)
    - [57. 모델 선택](#57-model-selection)
    - [58. 프롬프트 버전 관리](#58-prompt-versioning)
    - [59. 오류 처리](#59-error-handling)
    - [섀도 배포, 카나리 배포, 롤백](#production-rollout)

!!! concept-group cat-prod "에이전트를 활용한 소프트웨어 개발"
    - [저장소에서 에이전트가 작동하는 방식](#agent-loop)
    - [고쳐도 사라지지 않는 버그의 원인 찾기](#agent-debug-hypotheses)
    - [작업에 대한 접근법 선택](#agent-methods)
    - [명세 주도 개발](#agent-spec)
    - [수정 전 조사와 계획](#agent-research-plan)
    - [토큰과 문맥](#agent-context)
    - [스킬 연결](#agent-skills)
    - [스킬 업데이트 검토](#agent-skill-provenance)
    - [에이전트의 작업 환경인 하네스](#agent-harness)
    - [수동 점검을 테스트로 전환](#agent-script-workshop)
    - [일회성 스크립트로 하네스 확장하기](#agent-harness-growth)
    - [API 및 UI 하네스](#agent-harness-interfaces)
    - [하네스로 토큰 절감량 측정](#agent-harness-cost)
    - [에이전트 워크플로의 두 버전 비교](#agent-workflow-eval)
    - [AGENTS.md 위치 및 작성 내용](#agent-repo-instructions)
    - [프로젝트 구조, 명세서, 기록 및 검토](#agent-project-records)
    - [다음 작업 단위를 시작할 시점](#agent-entropy-routine)
    - [사용하지 않는 것처럼 보이는 코드 확인](#agent-dead-code)
    - [에이전트 권한 제한](#agent-action-permissions)
    - [외부 도구가 사용하는 식별자](#agent-tool-identity)
    - [두 조회 인터페이스 비교](#agent-tool-evals)
    - [협업과 인수인계](#agent-execution)
    - [마크다운 세션 기록](#agent-work-journal)
    - [로그에서 작업 재개](#agent-resume-journal)
    - [여러 세션에 걸쳐 기능 개발하기](#agent-multi-session)
    - [중단된 작업 복구](#agent-recovery)
    - [매장 담당자의 관점에서 인수 검사하기](#agent-acceptance)
    - [인수 검사 자체를 시험하기](#agent-independent-verification)
    - [코드베이스 엔트로피 제어](#agent-code-entropy)
    - [에이전트 간 변경 사항 검토](#agent-cross-review)
    - [조사 업무를 하위 에이전트에 위임](#agent-delegate-research)

[마지막 장](#book-conclusion)에서 실습 사례를 다시 살펴보세요.

---
