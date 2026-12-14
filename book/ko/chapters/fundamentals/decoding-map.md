# 디코딩 매개변수 맵 {#vi-params}

이 맵을 참조로 사용하세요. 처음 읽을 때는 [디코딩 개요](#llamacpp)부터 시작하세요. 필터를 알게 되면 여기로 돌아와 용어를 찾거나 [llama.cpp의 실행 순서](#12-sampler-chain)를 확인하세요.

**매개변수 그룹.** 아래 블록들은 목적에 따라 설정을 그룹화합니다. 맵상의 위치는 실행 순서를 지시하지 않습니다. 로짓 편향 (`logit_bias`)은 지정된 토큰 ID의 로짓에 오프셋을 추가합니다. DRY 페널티는 반복된 토큰 시퀀스의 길이에 의존합니다. 문법은 유효하지 않은 연속을 배제하므로, 탐욕적 디코딩은 허용된 점수가 가장 높은 토큰을 선택합니다.

!!! map-legend ""
    - **로짓 변환**{.logit-mod}
    - **구조적 제약**{.struct}
    - **분포**{.dist}
    - **후보 필터링**{.filter}
    - **반복 페널티**{.penalty}
    - **제어**{.ctrl}

!!! decoding-stage "원시 점수"
    - [`logits` 로짓 (점수 벡터)](#logits){.logit-mod}

!!! decoding-stage "편향과 페널티"
    - [`mod` 로짓 편향](#71-logit-bias){.logit-mod}
    - [`pen` 반복 페널티](#51-repeat-penalty){.penalty}
    - [`pen` 출현 페널티](#53-presence-penalty){.penalty}
    - [`pen` 빈도 페널티](#54-frequency-penalty){.penalty}

!!! decoding-stage "유효성 검사"
    - [`gram` GBNF 문법](#4-grammar-gbnf){.struct}
    - [`gram` JSON 스키마](#42-json-schema){.struct}

!!! decoding-stage "확률"
    - [`prob` 소프트맥스 (로짓 → P)](#softmax){.dist}

!!! decoding-stage "페널티 이후 일반 체인 단계"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` 온도](#21-temperature){.dist}

!!! decoding-stage "토큰 선택"
    - [`ctrl` 탐욕적(argmax)](#greedy){.ctrl}
    - [`ctrl` 시드](#seed){.ctrl}
    - [`alt` Mirostat (대체 분기)](#72-mirostat){.ctrl}

!!! decoding-stage "종료"
    - [`stop` EOS 토큰](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` 종료 시퀀스](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

문법은 선택된 토큰이 허용되는지 확인하며 필요에 따라 재표본추출에 참여합니다. 확률이 필요한 단계는 소프트맥스를 사용합니다. [순서가 중요한 예시](#12-sampler-chain)

### 매개변수 사이의 상호작용 {#decoding-interactions}

이 표는 공통 샘플러의 기본 경로와 별도의 Mirostat 경로를 보여 줍니다. 함께 쓸 수 있는 구조적 제약과 적용 순서나 누적 필터링에 주의해야 하는 조합은 색으로 표시했습니다. [Mirostat v2](#mirostat-v1-vs-v2) 경로에서는 온도를 적용한 뒤 정보량 임계값으로 토큰을 걸러 냅니다. 토큰을 하나 고를 때마다 임계값을 갱신합니다.

| | [Temp](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [Grammar](#4-grammar-gbnf){.term-link} | [Rep.Pen](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Temperature](#21-temperature){.term-link}** | — {.rel-cell-neutral} | T > 0에서 순위 유지 {.rel-cell-neutral} | 순서가 중요합니다 {.rel-cell-conflict} | 순서가 중요합니다 {.rel-cell-conflict} | T = 0은 유효함 {.rel-cell-synergy} | 페널티가 점수를 변경합니다 {.rel-cell-neutral} | Mirostat 전에 T {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | T > 0에서 순위 유지 {.rel-cell-neutral} | — {.rel-cell-neutral} | 두 가지 기준값 {.rel-cell-conflict} | 두 가지 기준값 {.rel-cell-conflict} | k = 1은 유효함 {.rel-cell-synergy} | 페널티가 최고점 후보를 변경할 수 있음 {.rel-cell-neutral} | Top-K가 우회됨 {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | 순서가 중요합니다 {.rel-cell-conflict} | 두 가지 기준값 {.rel-cell-conflict} | — {.rel-cell-neutral} | 두 가지 기준값 {.rel-cell-conflict} | 호환 가능 {.rel-cell-synergy} | 질량 변경 {.rel-cell-neutral} | Top-P 우회 {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | 순서가 중요합니다 {.rel-cell-conflict} | 두 가지 기준값 {.rel-cell-conflict} | 두 가지 기준값 {.rel-cell-conflict} | — {.rel-cell-neutral} | 호환 가능 {.rel-cell-synergy} | 기준값 변경 {.rel-cell-neutral} | Min-P 우회 {.rel-cell-neutral} |
| **[문법](#4-grammar-gbnf){.term-link}** | T = 0이 유효함 {.rel-cell-synergy} | k = 1이 유효함 {.rel-cell-synergy} | 호환 가능 {.rel-cell-synergy} | 호환 가능 {.rel-cell-synergy} | — {.rel-cell-neutral} | 유효한 후보에서 선택 {.rel-cell-neutral} | 호환 가능 {.rel-cell-synergy} |
| **[반복 페널티](#51-repeat-penalty){.term-link}** | 페널티가 점수를 변경합니다 {.rel-cell-neutral} | 페널티가 최고점 후보를 변경할 수 있습니다 {.rel-cell-neutral} | 질량 변경 {.rel-cell-neutral} | 기준값 변경 {.rel-cell-neutral} | 유효한 후보에서 선택 {.rel-cell-neutral} | — {.rel-cell-neutral} | 페널티 우회 {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | Mirostat 이전에 T {.rel-cell-neutral} | Top-K 우회 {.rel-cell-neutral} | Top-P 우회 {.rel-cell-neutral} | Min-P 우회 {.rel-cell-neutral} | 호환 가능 {.rel-cell-synergy} | 페널티 우회 {.rel-cell-neutral} | — {.rel-cell-neutral} |

예를 들어 top-K 이전에 적용된 페널티는 k = 1일 때도 최고점 후보를 변경할 수 있습니다. 문법을 사용하면 탐욕적 디코딩이 유효한 연속을 선택합니다. [GBNF 예제](#11-temperature00-top_k1-grammar)

---
