# [🔗Swagger API](https://app.swaggerhub.com/apis/gomarag/Diary/1.0.2-oas3)

### REST_API endpoint
권한 필요한 요청은 `자물쇠` 표시!

**main**

- [x]  `GET /`

**Essay**

- [x]  새 글 쓰기🔒 `POST /essay`
- [x]  마이스페이스(로그인 후 보이는 메인페이지) 로딩🔒 `GET /essays` || `GET /myspace` 중 좀 더 수긍할 만한 엔드포인트 고민중

---

- [x]  개별 글의 전체 내용 보기 🔒 `GET /essay/:essayId` -> (고민 중)처음에는 `마이스페이스`에서 리스트로 출력되는 개별 일기를 잘라서 보내려고 했는데, 같은 동작이니까 처음 요청 받을 때 개별 일기도 전체 데이터를 보낼까 생각 중
- [x]  개별 글 수정🔒 `PUT /essay/:essayId`
- [x]  개별 글 삭제(휴지통) 🔒`PATCH /essay/:essayId`

**user**

- [x]  가입 `POST /signup`
- [x]  로그인🔒 `POST /signin`
- [x]  로그아웃 🔒`POST /signout`

---

- [x]  마이페이지🔒 `GET /user/:userId`
- [x]  이름, 비번 수정 🔒`PATCH /user/:userId`
- [x]  회원탈퇴🔒 `DELETE /user/:userId`

**trash**

- [x]  휴지통 전체 리스트🔒 `GET /trash/:userId`
- [ ]  ~~휴지통 비우기 `DELETE /trash/:userId`~~
- [ ]  ~~휴지통 전체 복원 `PATCH /trash/:userId`~~

---

- [x]  휴지통의 개별 글 복원 🔒`PATCH /trash/:essayId`
- [x]  휴지통의 개별 글 삭제 🔒`DELETE /trash/:essayId`

**oauth**

- [ ]  가입 `POST /oauth/signup`
- [ ]  로그인🔒 `POST /oauth/signin`
- [ ]  로그아웃🔒 `POST /oauth/signout`

---

**Q. 이 부분 고민할 것!**

- [ ]  ~~마이페이지 `GET /oauth/:userId`~~
- [ ]  ~~이름, 비번 수정 `PATCH /oauth/:userId`~~
- [ ]  ~~회원탈퇴 `DELETE /oauth/:userId`~~