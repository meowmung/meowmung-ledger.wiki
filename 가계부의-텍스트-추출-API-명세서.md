 # 보험 추천 API 명세서(수정할거야)

## 1. API endpoint
- **Endpoint**: `/recommendation`
- **Method**: `POST`
- **설명**: 사용자의 입력을 기반으로 보험 상품을 추천합니다. OpenAI API를 활용하여 보험 관련 데이터를 처리하고 추천을 제공합니다.

## 2. Headers
| Header          | 값                       |
|-----------------|--------------------------|
| Authorization   | Bearer {OPENAI_API_KEY}  |
| Content-Type    | application/json         |

## 3. Body
```json
{
  "pet_type": "개",
  "gender": "F",
  "neutered": 1,
  "breed": "닥스훈트",
  "age": 5,
  "concerns": ["슬개골", "치과질환"]
}

## 4. Response
{
  "company": "메리츠",
  "insurance": "메리츠 펫퍼민트 반려견 보험",
  "special_terms": ["반려동물 의료비 특별약관"]
}

