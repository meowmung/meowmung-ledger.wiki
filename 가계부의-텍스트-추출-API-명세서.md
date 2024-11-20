## 1. API endpoint
- **Endpoint**: `/ledger_receipt`
- **Method**: `POST`
- **설명**: 영수증 이미지의 텍스트를 추출하여 가계부에 반영합니다. (사용자의 영수증 이미지 입력을 기반으로 필요로 하는 영수증 내 카테고리(날짜, 장소, 상품명, 금액)를 텍스트로 추출하여 파싱 후 가계부에 반영합니다.)

## 2. Headers

| Header          | 값                       |
|-----------------|--------------------------|
| Authorization   | Bearer {OPENAI_API_KEY}  |
| Content-Type    | application/json         |

## 3. Body (Base64 인코딩 방식)

```json
{
    "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA... (이하 생략)"
}
```

| Field       | Type   | Description                                        |
|-------------|--------|----------------------------------------------------|
| image       | file   | 업로드할 이미지 파일                               |

## 4. Response

```json
{
  "date": "2023-10-15",
  "location": "경기도 하남시 루트231",
  "items": [
    {
      "name": "장난감",
      "price": 4500,
      "category": "애완용품"
    },
    {
      "name": "사료",
      "price": 70000,
      "category": "식비"
    }
  ],
  "total_amount": 74500
}
```

| 필드명          | 타입       | 설명                                  |
|-----------------|------------|-----------------------------------|
| date            | string     | 영수증 날짜 (YYYY-MM-DD 형식)         |
| location        | string     | 영수증에 표시된 장소 또는 매장 이름       |
| items           | list       | 영수증에 포함된 상품 목록               |
| items.name      | string     | 각 상품의 이름                       |
| items.price     | integer    | 각 상품의 가격                       |
| items.category  | string     | 각 상품의 카테고리                    |
| total_amount    | integer    | 영수증의 총 금액                     |





