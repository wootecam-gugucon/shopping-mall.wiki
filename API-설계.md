# 사용자 인증
## 회원가입
### Request
```
POST /signup

{
    "password": "password",
    "passwordCheck": "passwo",
    "email": "admin@email.com",
    "nickname": "어드민"
}
```

### Response
#### Success
```
HTTP 201
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이미 회원가입된 이메일입니다. |
| 400 | 비밀번호와 비밀번호 확인이 서로 다릅니다. |
| 400 | 이메일 형식이 올바르지 않습니다. |
| 400 | 비밀번호 형식이 올바르지 않습니다. |
| 400 | 필수 항목이 누락되었습니다. |

## 로그인
### Request
```
POST /login

{
    "password": "password",
    "email": "admin@email.com"
}
```

### Response
#### Success
```
HTTP 200 

{
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjcyNjUyMzAwLCJleHAiOjE2NzI2NTU5MDAsInJvbGVzIjpbIlJPTEVfQURNSU4iLCJST0xFX0FETUlOIl19.uaUXk5GkqB6QE_qlZisk3RZ3fL74zDADqbJl6LoLkSc"
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이메일 혹은 비밀번호가 일치하지 않습니다. |
| 400 | 이메일 항목이 존재해야 합니다. |
| 400 | 비밀번호 항목이 존재해야 합니다. |

## 로그아웃
### Request

```
POST /logout
Authorization: Bearer {Jwt}
```

### Response
#### Success
```
HTTP 200 
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |
| 400 | 유효하지 않은 요청입니다. |

# 장바구니
## 장바구니 조회
### Request
```
GET /cart/items
Authorization: Bearer {Jwt}
```

### Response
#### Success
```
HTTP 200

[
    {
        "id": 1,
        "name": "물",
        "imageUrl": "/water.jpg",
        "quantity": 2,
    },
    {
        "id": 2,
        "name": "컴퓨터",
        "imageUrl": "/computer.jpg",
        "quantity": 1,
    }
]
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |

## 장바구니에 아이템 추가
### Request
```
POST /cart/items
Authorization: Bearer {Jwt}

{
    "productId": 1,
    "quantity": 1
}
```

### Response
#### Success
```
HTTP 200
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |
| 404 | 존재하지 않는 상품입니다. |
| 400 | 추가 수량은 1 이상이어야 합니다. |

## 장바구니 아이템 수량 변경
### Request
```
PATCH /cart/items/1
Authorization: Bearer {Jwt}

{
    "quantity": 5
}
```

### Response
#### Success
```
HTTP 200

{
    "id": 1,
    "name": "컴퓨터",
    "imageUrl": "/computer.jpg",
    "quantity": 5,
}
```

#### Fail
| HTTP 상태 코드 | 메시지 | 비고 |
| --- | --- | --- |
| 401 | 로그인이 필요합니다. |  |
| 404 | 존재하지 않는 상품입니다. | 타인의 장바구니 아이템에 접근할 때, 존재하지 않는 아이템에 접근할 때 |
| 400 | 추가 수량은 1 이상이어야 합니다. |  |

## 장바구니 아이템 삭제
### Request
```
DELETE /cart/items/1
Authorization: Bearer {Jwt}
```

### Response

#### Success
```
HTTP 204
```

#### Fail
| HTTP 상태 코드 | 메시지 | 비고 |
| --- | --- | --- |
| 401 | 로그인이 필요합니다. |  |
| 404 | 존재하지 않는 상품입니다. | 타인의 장바구니 아이템에 접근할 때, 존재하지 않는 아이템에 접근할 때 |

# 상품 관리
## 상품 전체 목록 조회
### Request
```
GET /products
```

### Response
#### Success
```
HTTP 200

[
    {
        "id": 1,
        "name": "물",
        "imageUrl": "/water.jpg",
        "price": 10000,
        "stock": 200,
    },
    {
        "id": 2,
        "name": "컴퓨터",
        "imageUrl": "/computer.jpg",
        "price": 2000000,
        "stock": 15
    }
]
```

## 상품 상세 목록 조회
### Request
```
GET /products/1
```

### Response
#### Success
```
HTTP 200

{
    "id": 1,
    "name": "물",
    "imageUrl": "/water.jpg",
    "price": 10000,
    "stock": 200
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 404 | 존재하지 않는 상품입니다. |

# 상품 검색
## 상품 검색 및 정렬
### Request
```
 GET /products?sort=money,desc
```

```
 GET /products/search?keyword=물&sort=money,desc
```

### Response
#### Success
```
HTTP 200

[
    {
        "id": 1,
        "name": "물",
        "imageUrl": "/water.jpg",
        "price": 10000,
        "stock": 200,
    },
    {
        "id": 2,
        "name": "물티슈",
        "imageUrl": "/water-tissue.jpg",
        "price": 2000,
        "stock": 1000,
    }
]
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 검색어 형식이 올바르지 않습니다. |
| 400 | 정렬 카테고리가 올바르지 않습니다. |
| 400 | 정렬 순서가 올바르지 않습니다. |

# 주문
## 주문 전체 내역 조회
### Request
```
GET /orders
Authorization: Bearer {Jwt}
```

### Response
#### Success
```
HTTP 200

[
    {
        "id": 2,
        "totalPrice": 27000
        "items": [
            {
                "id": 3,
                "name": "책",
                "imageUrl": "/book.jpg",
                "price": 15000,
                "quantity": 1,
            },
            {
                "id": 4,
                "name": "마우스",
                "imageUrl": "/mouse.jpg",
                "price": 12000,
                "quantity": 1,
            }
        ]
    },
    {
        "id": 1,
        "totalPrice": 26000
        "items": [
            {
                "id": 1,
                "name": "물",
                "imageUrl": "/water.jpg",
                "price": 10000,
                "quantity": 2,
            },
            {
                "id": 2,
                "name": "물티슈",
                "imageUrl": "/water-tissue.jpg",
                "price": 2000,
                "quantity": 3,
            }
        ]
    },
]
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |

## 주문 세부 내역 조회
### Request
```
GET /orders/1
Authorization: Bearer {Jwt}
```

### Response
#### Success
```
HTTP 200

{
    "id": 1,
    "totalPrice": 26000
    "items": [
        {
            "id": 1,
            "name": "물",
            "imageUrl": "/water.jpg",
            "price": 10000,
            "quantity": 2,
        },
        {
            "id": 2,
            "name": "물티슈",
            "imageUrl": "/water-tissue.jpg",
            "price": 2000,
            "quantity": 3,
        }
    ]
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |
| 404 | 존재하지 않는 주문 내역입니다. |

## 주문 요청
### Request
```
POST /orders
Authorization: Bearer {Jwt}
```

### Response
#### Success
```
HTTP 201
Location: /orders/1

{
    "id": 1,
    "totalPrice": 26000
    "items": [
        {
            "id": 1,
            "name": "물",
            "imageUrl": "/water.jpg",
            "price": 10000,
            "quantity": 2,
        },
        {
            "id": 2,
            "name": "물티슈",
            "imageUrl": "/water-tissue.jpg",
            "price": 2000,
            "quantity": 3,
        }
    ]
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 401 | 로그인이 필요합니다. |
| 400 | 주문할 아이템이 없습니다. |
| 400 | 재고가 없습니다. |

# 결제
## 일반 결제 생성 요청
### Request
```
PUT /api/v1/pay/toss

{
    "orderId": 1,
}
```

### Response
#### Success
```
HTTP 200

{
    "payId": 1
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이미 결제된 주문인 경우 |
| 404 | 존재하지 않는 주문인 경우, 다른 회원의 주문인 경우 |

## 포인트 결제 요청
### Request
```
PUT /api/v1/pay/point

{
    "orderId": 1,
}
```

### Response
#### Success
```
HTTP 200

{
    "orderId": 1
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이미 결제된 주문인 경우 |
| 400 | 포인트가 부족한 경우 |
| 404 | 존재하지 않는 주문인 경우, 다른 회원의 주문인 경우 |

## 결제 정보 조회 요청
### Request
```
GET /api/v1/pay/1
```

### Response
#### Success
```
HTTP 200

{
    "encodedOrderId": "MTEtLey5mO2CqC0tMjAyMy0wOC0xN1QxNzoyNzoxNy4zNDY3ODQ=",
    "orderName": "치킨 외 1건",
    "price": 45000,
    "customerEmail": "test_email@woowafriends.com",
    "customerName": "tester1",
    "customerKey": "c4ca4238-a0b9-3382-8dcc-509a6f75849b",
    "successUrl": "{ORIGIN}/pay/loading-popup",
    "failUrl": "{ORIGIN}/pay/fail-popup"
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이미 결제된 주문인 경우 |
| 404 | 존재하지 않는 주문인 경우, 다른 회원의 주문인 경우 |

## 결제 정보 조회 요청
### Request 
```
POST /api/v1/pay/validate

{
    "paymentKey": "...",
    "orderId": {base64 encoded},
    "amount": 20000,
    "paymentType": "..."
}
```

### Response
#### Success
```
HTTP 200

{
    "orderId": 9
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 이미 결제된 주문인 경우, 재고가 부족한 경우 |
| 404 | 존재하지 않는 주문인 경우, 다른 회원의 주문인 경우 |
| 500 | 외부 API 호출에 실패한 경우 |

# 포인트
## 포인트 충전 요청
### Request
```
PUT /api/v1/point

{
    "point": 10000,
}
```

### Response
#### Success
```
HTTP 200
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 포인트 값이 0이거나 음수인 경우 |

# 별점 리뷰
## 별점 생성
### Request
```
 POST /api/rate/
```

### Response
```
HTTP 201
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 400 | 별점은 1이상 5이하의 정수여야 합니다 |
| 400 | 이미 평가를 완료한 주문 상품입니다 |
| 404 | 유효하지 않은 주문 상품 정보입니다 |

## 별점 조회
### Request
```
 GET /api/rate/product/{productId}
```

### Response
```
HTTP 200

{
    rateCount: 15
    averageScore: 3.2
}
```

#### Fail
| HTTP 상태 코드 | 메시지 |
| --- | --- |
| 404 | 존재하지 않는 상품입니다 |