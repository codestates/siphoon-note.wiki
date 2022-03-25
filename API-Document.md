# [🔗Swagger로 작성중인 REST_API](https://app.swaggerhub.com/apis-docs/gomarag/Diary/2.0.0#/)

### REST_API endpoint
권한 필요한 요청은 `자물쇠` 표시!

**main**

- [ ]  `GET /`

**Essay**

- [x]  새 글 쓰기🔒 `POST /essays/:userId`
- [x]  마이스페이스 로딩🔒 `GET /essays/:userId`

---

- [x]  글 전체보기 🔒 `GET /essays/:userId/:essayId`
- [x]  글 수정🔒 `PUT /essays/:userId/:essayId`
- [x]  글 삭제(휴지통) 🔒`PATCH /essays/:userId/:essayId`

**user**

- [x]  가입 `POST /users/signup`
- [x]  로그인🔒 `POST /users/signin`
- [ ]  로그아웃 🔒`POST /users/signout`

---

- [ ]  마이페이지🔒 `GET /users/:userId`
- [x]  이름, 비번 수정 🔒`PATCH /users/:userId`
- [x]  회원탈퇴🔒 `DELETE /users/:userId`

**trash**

- [ ]  휴지통 전체 리스트🔒 `GET /trash/:userId`
- [ ]  ~~휴지통 비우기 `DELETE /trash/:userId`~~
- [ ]  ~~휴지통 전체 복원 `PATCH /trash/:userId`~~

---

- [ ]  휴지통의 개별 글 복원 🔒`PATCH /trash/:userId/:essayId`
- [ ]  휴지통의 개별 글 삭제 🔒`DELETE /trash/:userId/:essayId`

**oauth**

- [ ]  가입 `POST /oauth/signup`
- [ ]  로그인🔒 `POST /oauth/signin`
- [ ]  로그아웃🔒 `POST /oauth/signout`

---

**Q. 이 부분 고민할 것!**

- [ ]  ~~마이페이지 `GET /oauth/:userId`~~
- [ ]  ~~이름, 비번 수정 `PATCH /oauth/:userId`~~
- [ ]  ~~회원탈퇴 `DELETE /oauth/:userId`~~