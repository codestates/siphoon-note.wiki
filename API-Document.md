# [🔗Swagger로 작성중인 REST_API](https://app.swaggerhub.com/apis-docs/gomarag/Diary/2.0.0#/)

# REST_API VERSION 1.0
[📌API_URL.config 링크](https://github.com/codestates/im36project06/pull/1)<br>
📌status: Number
- [ ] TokenExpiredError의 status, message 추가
- [ ] InvalidTokenError의 status, message 추가

## 📝Diaries
### 1. 일기장 보기
**❓Request**<br>
**GET ${API_GET_DIARIES}**  HTTP/1.1<br>
content-type: application/json<br>
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
**✔Response**<br>
content-type: application/json; charset=utf-8
```jsx
{
  "status": Number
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
|status|message|
|------|---|
|200|OK|
|401|Unauthorized|
|404|Not Found|
|500|Internal Server Error|

***
  
### 2. 새 일기 쓰기
**❓Request**<br>
**POST ${API_WRITE_DIARIES}** HTTP/1.1<br>
content-type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "content": String,
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
}
```
|status|message|
|------|---|
|201|Created|
|400|Bad Request|
|401|Unauthorized|
|500|Internal Server Error|
***
### 3. 일기 수정
### 4. 일기 삭제
**❓Request**<br>
**PATCH ${API_DELETE_DIARIES}** HTTP/1.1<br>
content-type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "diaryId": Number,
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
}
```
|status|message|
|------|---|
|200|OK|
|400|Bad Request|
|401|Unauthorized|
|500|Internal Server Error|
***
### 5. 휴지통 확인
**❓Request**<br>
**GET ${API_GET_TRASH}**  HTTP/1.1<br>
content-type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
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
|status|message|
|------|---|
|200|OK|
|404|Not Found|
|401|Unauthorized|
|500|Internal Server Error|
***
### 5. 휴지통의 일기 복원
**❓Request**<br>
**PATCH ${API_RESTORE_TRASH}**  HTTP/1.1<br>
content-type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "diaryId": Number,
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
  "diaryId": Number
}
```
|status|message|
|------|---|
|200|OK|
|400|Bad Request|
|401|Unauthorized|
|500|Internal Server Error|
***
### 6. 휴지통의 일기 삭제
**❓Request**<br>
**DELETE ${API_DELETE_TRASH}**  HTTP/1.1<br>
content-Type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "diaryId": Number,
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": String,
  "message": String,  
  "diaryId": Number
}
```
|status|message|
|------|---|
|200|OK|
|400|Bad Request|
|401|Unauthorized|
|500|Internal Server Error|
***
## 🏆Record
### 1. 유저의 기록 조회
### 2. *유저의 기록 업데이트

## 😎USER
### 1. 회원가입
**❓Request**<br>
**POST ${API_USER_SIGNUP}** HTTP/1.1<br>
content-Type: application/json
```jsx
{
  "email": String,
  "password": String,
  "name": String
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "status": Number,
  "message": String
}
```
|status|message|
|------|---|
|201|Created|
|400|Bad Request|
|409|Conflict: email exists|
|500|Internal Server Error|
***
### 2. 로그인
**❓Request**<br>
**POST ${API_USER_SIGNIN}** HTTP/1.1<br>
content-Type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "email": String,
  "password": String,
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "status": Number,
  "message": String,
  // accessToken이 유효하지 않다면
  // refreshToken으로 재발급된 accessToken을 클라이언트에게 전달할 수 있음
}
```
|status|message|
|------|---|
|200|OK|
|400|Bad Request|
|401|Unauthorized|
|404|Not Found|
|500|Internal Server Error|
***
### 3. 로그아웃
**❓Request**<br>
**DELETE ${API_USER_SIGNOUT}** HTTP/1.1<br>
content-Type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
}
```
|status|message|
|------|---|
|200|OK|
|401|Unauthorized|
|500|Internal Server Error|
***
### 4. 회원 정보 수정
**❓Request**<br>
**PATCH ${API_USER_UPDATE}** HTTP/1.1<br>
content-Type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
```jsx
{
  "password": String,
  "name": String
}
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
}
```
|status|message|
|------|---|
|200|OK|
|401|Unauthorized|
|500|Internal Server Error|
***
### 5. 회원 탈퇴
**❓Request**<br>
**DELETE ${API_DELETE_ACCOUNT}** HTTP/1.1<br>
content-Type: application/json
```
cookie: [
  accessToken=${accessToken},
  refreshToken=${refreshToken},
]
```
**✔Response**<br>
content-Type: application/json;charset=UTF-8
```jsx
{
  "status": Number,
  "message": String,
}
```
## 💬 소셜 유저 CRUD
### 1. 카카오
### 2. 구글
### 3. 깃헙?