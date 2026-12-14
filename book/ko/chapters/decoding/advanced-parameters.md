# 7. 특수 매개변수 참조 {#7}

## 7.1 로짓 편향 {#71-logit-bias}

| 매개변수 | 유형 | 목적 |
| --- | --- | --- |
| `logit_bias` | 쌍의 배열 | 네이티브 `/completion`에서 `[token_id, bias]`는 토큰 점수를 조정하고 `[token_id, false]`는 이를 금지합니다. |

[샘플링](#sampling){.term-link} 전에 **적용**되며, 로짓이 수정될 때입니다.

```
logit[token_id] += bias_value
```

| 편향 | 효과 | 일상 예시 |
| --- | --- | --- |
| 큰 양수 | 허용된 토큰의 점수 상승 | 제품을 눈에 띄는 곳에 배치합니다. |
| +5에서 +10 | 강한 선호 | 우유를 홍보하고 할인합니다. |
| +1에서 +3 | 약한 선호 | 우유를 계산대 근처로 옮깁니다. |
| 0 | 변경 없음 | 선반을 그대로 둡니다. |
| −1에서 −3 | 약한 억제 | 우유를 높은 선반에 둡니다. |
| 기본 API에서 `false` 지정 | 토큰 제외 | 선반에서 물건 빼기 |

ID는 토크나이저에 따라 달라집니다. 예를 들어 `"logit_bias": [[123, -2.0]]`는 토큰 123의 점수를 낮춥니다. 단어는 여러 토큰을 포함하거나 앞쪽 공백을 가진 변형을 가질 수 있습니다. [llama-server 매개변수 형식](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 7.2 Mirostat {#72-mirostat}

Mirostat은 피드백을 받아 샘플링 방식을 조절합니다. 토큰을 하나 생성할 때마다 그 토큰의 정보량(surprisal) `−log₂ p`를 목표 평균 `tau`와 비교해 임계값을 갱신합니다. 토큰당 평균 정보량이 5비트라면 펄플렉서티는 `2⁵ = 32`입니다. 이 값은 제어 목표이므로 짧은 응답 하나에서 구한 평균은 다를 수 있습니다. [Basu 외, Mirostat](https://arxiv.org/abs/2007.14966)

| 매개변수 | 유형 | 목적 |
| --- | --- | --- |
| `mirostat` | int | 모드: 0 = 끄기, 1 = v1, 2 = v2 |
| `mirostat_tau` | float | 목표 평균 정보량. 기본값은 토큰당 5비트 |
| `mirostat_eta` | float | 적응률 (0.1) |

### Mirostat v1 대 v2 {#mirostat-v1-vs-v2}

- **v1**은 분포의 모양을 추정하고 후보 개수 k를 선택합니다.
- **v2**는 현재 정보량 임계값으로 후보를 걸러 내고 토큰을 하나 뽑은 뒤 임계값을 조절합니다.

### 호환성 {#_10}

`mirostat = 1` 또는 `2`일 때 공통 샘플러는 ‘온도 → Mirostat’라는 별도 경로를 만듭니다. 이 경로에서는 일반적인 top-K, top-P, min-P 체인을 실행하지 않습니다. 문법을 켜 두었다면 토큰이 유효한지는 여전히 검사합니다. 제약이 엄격하면 후보가 하나만 남기도 합니다. [두 경로를 구성하는 코드](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

---

## 7.3 DRY(Don’t Repeat Yourself) {#73-dry-dont-repeat-yourself}

| 매개변수 | 유형 | 목적 |
| --- | --- | --- |
| `dry_multiplier` | float | 페널티 승수 (0은 DRY를 비활성화합니다) |
| `dry_base` | float | 지수 페널티의 밑 (1.75) |
| `dry_allowed_length` | int | 페널티가 적용되지 않는 반복 길이 |
| `dry_penalty_last_n` | int | 되돌아보기 윈도우 |
| `dry_sequence_breakers` | 문자열 배열 | 줄 바꿈과 같은 구분자는 매칭을 종료합니다. 구분자는 여러 토큰을 가로질러 확장될 수 있습니다. |

DRY는 **반복된 시퀀스**(n-gram)를 감지하여 지수적으로 페널티를 부과합니다. [repeat_penalty](#51-repeat-penalty){.term-link}는 개별 토큰에 작용하는 반면, DRY는 **반복 패턴**에 반응합니다.

!!! analogy "일상 속 비유"
    편집자는 한 페이지에서 "why"를 여러 번 보게 됩니다. 이는 여러 다른 문장에 속할 수 있습니다. 작가가 "이 특정 날에 왜"로 긴 연설을 다시 시작하면, 반복된 구절이 이제 어텐션을 받을 가치가 있습니다. DRY도 반복된 시퀀스의 길이를 고려합니다.

대표 텍스트를 시도해 보세요. 설정이 불필요한 반복을 억제하면서 필요한 인용과 고정된 표현을 보존합니까?

---

## 7.4 페널티와 줄바꿈 {#74-penalties-n-}

검토된 수정본에서 공통 CLI에는 `no_penalize_nl` 플래그가 없습니다. 형식이 줄바꿈을 요구하는 경우 문법에 표현하세요. 줄 경계에서 DRY 반복 추적을 중지하려면 `dry_sequence_breakers`를 사용하세요. 이 설정은 DRY에만 적용됩니다.

---
