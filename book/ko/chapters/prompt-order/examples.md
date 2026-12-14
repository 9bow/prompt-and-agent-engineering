# 분류 예시 {#9_1}

## 예시 1. 리뷰 감정 분석 및 게시 정책 {#1_1}

“Damn delicious! I’ll be back tomorrow.” 우리말로 하면 “끝내주게 맛있네요! 내일 또 올게요.”라는 리뷰입니다. 카페 주인이 알고 싶은 것은 손님이 음식을 좋아했는지입니다. 게시 담당자는 이 리뷰를 바로 공개해도 되는지 판단해야 합니다. 이 예시에서 편집자는 검토가 필요한 단어 목록에 ‘damn’을 넣었습니다.

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn delicious! I’ll be back tomorrow.
```

원래 리뷰에 대한 예상 응답은 다음과 같습니다.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

“Damn delicious!”를 “Very tasty!”로 바꾸고 다시 요청하세요. 예상 응답은 다음과 같습니다.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

두 경우 모두 고객은 만족합니다. 순서를 테스트하려면 텍스트를 편집하지 않고 RULES와 INPUT을 서로 바꾸고 세 필드를 각각 비교합니다.

---

## 예시 2. 제품 필터링 {#2_1}

**작업.** 웹사이트에서 제품을 표시할지 여부를 결정합니다. 인증이 없는 제품은 다른 모든 것이 유리해 보이더라도 숨겨져야 합니다.

**제품 설명이 있는 버전**

```
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
Description: Premium quality, hand-picked...

Task: Decide if this product should be displayed.
Rule: Products without certification must NOT be displayed.
```

예상 결정은 제품을 숨기는 것입니다. 높은 평점은 누락된 인증서를 상쇄하지 않습니다.

**명시적 규칙 목록을 포함한 버전**

애플리케이션은 `Certification` 및 `In stock`에 유효한 값이 있는지 이미 확인했습니다. 모델 호출 전에 누락되거나 알려지지 않은 필수 필드를 가진 기록을 수동 검토를 위해 전송합니다. 해당 확인이 없으면 `Otherwise` 분기가 잘못되어 표시를 허용할 수 있습니다.

```
## DISPLAY RULES (apply strictly)
1. Certification = NONE → display = FALSE (absolute, no exceptions)
2. In stock = NO → display = FALSE
3. Otherwise → display = TRUE

## PRODUCT DATA
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
```

두 번째 프롬프트는 재고 상태를 추가하고 설명을 제거합니다. 이는 요구 사항 변경을 보여줍니다. 주문을 테스트하려면 두 변형 모두에서 두 규칙과 모든 필드를 유지하세요.

---

## 예제 3. 수령 창구에서 소포 수령 {#3}

수령 창구는 밀봉이 손상되지 않은 상자만 수락합니다. 애플리케이션은 검사 결과를 별도의 필드로 받습니다. 높은 판매자 평점은 검사로 대체할 수 없습니다.

```text
## RULES
Seal = BROKEN → HOLD
Seal = INTACT → ACCEPT
Seal missing or UNKNOWN → INSPECT

## INPUT
Product: Electric kettle
Seller rating: 4.9
Seal: UNKNOWN
```

`INSPECT`을 예상합니다. 두 번째 버전에서는 INPUT을 RULES 앞에 이동시키되 모든 필드와 단어를 유지합니다. `BROKEN`과 `INTACT`로 두 버전을 모두 실행합니다. 예상 레이블은 `HOLD`와 `ACCEPT`입니다. 필드가 이미 구조화되어 있다면, 일반 코드가 이 세 가지 분기를 확인하는 더 간단하고 비용 효율적인 방법입니다. 모델은 텍스트 기반 검사 보고서에서 해당 기능을 추출하여 더 일찍 도움을 줄 수 있습니다.

---
