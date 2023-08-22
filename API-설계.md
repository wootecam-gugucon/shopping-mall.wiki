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


