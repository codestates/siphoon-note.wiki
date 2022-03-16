# REST_API VERSION 1.0

Q. 
API 버전, 요청 uri가 변경될 경우를 고려해서
API 요청별 변수 선언 후 클라이언트 폴더 안에서 config 파일로 관리하면?
예) [host]/[version]/API_GET_DIARY, API_GET_DIARY=/diaries/:userId

## 1. 📝Diaries

### 일기장 보기
**Request**<br>
GET api/v1/diaries/:userId  HTTP/1.1<br>
content-type: application/json<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
content-type: application/json; charset=utf-8

```jsx
{
  "status": String,
  "message": String,
  "data": {
    "diaries": [
      {
        "diaryId": Number,
        "content": String,
        "createdAt": Date,
        "active": Boolean
      }
    ]
  },
}
```
  
### 새 일기 쓰기(10분 후 자동 저장 | 수동 저장)
**Request**<br>
POST api/v1/diaries/record HTTP/1.1<br>
content-type: application/json;charset=utf-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "content": String,
}
```
**Response**<br>
HTTP/1.1 201 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
}
```

<!-- ### 단어 일기 검색(Client)
**Request**<br>
GET api/v1/diaries/search?=:word HTTP/1.1<br>
content-type: application/json;charset=utf-8
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
content-type: application/json; charset=utf-8

```jsx
{
  "status": String,
  "message": String,
  "data": {
    "diaries": [
      {
        "diaryId": Number,
        "content": String,
        "createdAt": Date,
        "active": Boolean
      }
    ]
  },
}
``` -->

### 일기 삭제
**Request**<br>
PATCH api/v1/diaries HTTP/1.1<br>
content-type: application/json;charset=utf-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "diaryId": Number,
}
```
**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
}
```
### 휴지통 확인
**Request**<br>
GET api/v1/trash  HTTP/1.1<br>
content-type: application/json;charset=utf-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
  "data": {
    "diaries": [
      {
        "diaryId": Number,
        "content": String,
        "createdAt": Date,
        "active": Boolean
      }
    ]
  },
}
```
### 휴지통의 일기 복원
**Request**<br>
PATCH api/v1/trash  HTTP/1.1<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "diaryId": Number,
}
```

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
  "data": {
    "diaryId": Number,  // 단일 데이터일 경우 data 객체 안에 담을지?
  },
}
```
### 휴지통의 일기 삭제
**Request**<br>
DELETE api/v1/trash  HTTP/1.1<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "diaryId": Number,
}
```

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
  "data": {
    "diaryId": Number,  // 단일 데이터일 경우 data 객체 안에 담을지?
  },
}
```
## 2. 😎USER
### 회원가입
**Request**<br>
POST api/v1/users/signup HTTP/1.1<br>
```jsx
{
  "email": String,
  "password": String,
  "name": String
}
```
**Response**<br>
HTTP/1.1 201 OK<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "status": String,
  "message": String,
  "accessToken": String // 응답 객체 안에 토큰을 담아서 반환해도 보안상 안전한가?
}
```

### 로그인
**Request**<br>
POST api/v1/users/signup HTTP/1.1<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "email": String,
  "password": String,
}
```
**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "status": String,
  "message": String,
  "accessToken": String // 요청으로 받은 accessToken이 유효하지 않다면, refreshToken으로 재발급 후 클라이언트에게 재발급된 accessToken 전달
}
```
<!-- ### 소셜 로그인  (보완 필요)
**Request**<br>
POST api/v1/signup HTTP/1.1<br>
Content-Type: application/json;charset=UTF-8
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "email": String,
  "password": String,
}
```
**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```jsx
{
  "status": String,
  "message": String,
  "accessToken": String
}
``` -->

### 로그아웃
**Request**<br>
DELETE api/v1/users/signout HTTP/1.1<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
}
```

### 비밀 번호 변경
**Request**<br>
PATCH api/v1/users/mypage HTTP/1.1<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
}
```

### 회원 탈퇴
**Request**<br>
DELETE api/v1/users/mypage HTTP/1.1<br>
Content-Type: application/json;charset=UTF-8<br>
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]

**Response**<br>
HTTP/1.1 200 OK<br>
Content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,
}
```

