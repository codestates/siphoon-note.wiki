## 💬 데이터베이스 관점에서 정리한 서비스 요구사항

<details>
<summary> 글쓰기</summary>

1. 하나의 `글`은 최대 2천자의 내용, 작성일자, 수정일자, 태그 정보를 갖는다.
2. 한 명의 `사용자`는 여러 개의 글을 작성할 수 있다.
3. 사용자는 글 작성 시 서비스가 제공해주는 `오늘의 글감` 키워드를 제공받는다.
4. 서비스는 최대 30개의 글감 키워드를 가지며 사용자에게 `오늘의 글감`으로 하루에 1개씩 매일 다른 키워드를 제공한다. 
5. 사용자는 자신이 작성한 `글 목록`을 최신 순대로 볼 수 있다.
6. 사용자는 하나의 글에 최대 3개의 `태그`를 달 수 있다.
7. 하나의 `태그`는 최대 5자의 길이 제한이 있다.
8. 사용자는 본인의 페이지에서 그 동안 작성한 `태그를 모아서` 볼 수 있다.
9. 사용자가 `태그`를 클릭하면, 해당 태그가 포함된 글만 모아서 볼 수 있다.
10. 사용자는 작성한 글 내용을 `수정` 가능하다.
11. 사용자는 작성한 글을 하나씩 `삭제`할 수 있다.
12. 사용자는 삭제한 글을 `휴지통`에서 모두 확인 가능하다.
13. 사용자는 휴지통의 목록에서 개별 글을 `복원`할 수 있다.
14. 사용자는 휴지통의 목록에서 개별 글을 `영구 삭제`할 수 있다.
</details>

<details>
<summary>습관 데이터</summary>

1. 본인의 `총 글 개수`를 확인할 수 있다.
2. 본인의 `연속 작성 일자`를 확인할 수 있다.
3. 사용자는 월별 캘린더에서 일자별 작성 유무를 확인할 수 있다.
4. *`연속 작성 일자`가 주간 기준 상위 4명에 포함된다면 랜딩페이지에서 `이 주의 사용자`로 소개될 수 있다.
</details>

<details>
<summary>회원 정보와 권한</summary>

1. 사용자는 회원 가입 시 `이메일`, `비밀번호`, `서비스에서 사용할 이름`을 필수로 입력하고 서비스를 사용할 수 있다.
2. 사용자가 가입할 때 필수로 입력하는 이메일은 다른 사용자와 중복되어선 안된다.
3. 사용자가 가입할 때 필수로 입력하는 비밀번호는 영문 포함, 숫자, 특수 문자를 포함하며 총 길이 8자 이상이어야 한다.
4. 사용자는 회원 가입 시 `성별`, `사는 곳`, `생년월일`등을 선택적으로 입력할 수 있다.
5. 사용자는 로그인 후 필수 입력 항목인 `비밀번호`, `사용자 이름`을 수정할 수 있다.
6. 사용자는 회원가입 이후 언제든지 `선택 항목`을 추가 입력, 수정 혹은 삭제 가능하다.
7. 사용자가 본인의 `스페이스`에 접근하기 위해서는 반드시 로그인 된 상태여야 한다.
8. ~사용자는 로그인 시 `자동 로그인`을 설정할 수 있다. 기간 3주? 그럼 이걸 세션에 저장해야 하나~
9. ~사용자는 본인의 `구글`, `카카오`, `깃헙` 계정으로 서비스에 가입할 수 있다. 가입이 되는거랑 로그인이 되는거랑은 다르겠지~
</details>

<details>
<summary>각 개체와 속성</summary>

### 1. Essay 사용자가 작성한 글과 관련된 속성의 집합
|field|속성 이름|type|null|
|------|---|---|---|
|id|기록물 고유id|int|PK|
|content|기록물의 내용|varchar|X|
|created_at|해당 기록을 작성한 시간|timestamp|X|
|updated_at|해당 기록의 수정이 발생한 시간|timestamp|X|
|is_deleted|삭제여부 (default:false)|boolean|X|


### 2. User 사용자 정보
|field|속성 이름|type|null|
|------|---|---|---|
|id| 고유id|uuid|PK|
|refresh_token|액세스 토큰 유효성 판단을 위한 토큰|varchar(255)|X|
|email|이메일|varchar(45)|X|
|password|비밀번호|varchar(45)|X|
|created_at|가입일자|timestamp|X|
|updated_at|정보수정일자|timestamp|X|
|gender|성별|**int(enum?)**|O|
|birthday|생년월일 (yyyy-mm-dd)|date|O|
|region|사는 곳|**int(enum?)**|O|

### 3. Image사용자 가입 시 서비스가 임의로 제공하는 프로필 이미지
|field|속성 이름|type|null|
|------|---|---|---|
|id|이미지 고유 id|int|PK|
|image_url|이미지 url|varchar(45)|X|

### 4. Tag 사용자가 직접 작성하는 태그 리스트
|field|속성 이름|type|null|
|------|---|---|---|
|id|태그 id|int|PK|
|tag_name|태그 이름|varchar(45)|X|

### 5. Record
|field|속성 이름|type|null|
|------|---|---|---|
|id|습관 기록의 id|int|PK|
|essay_total|태그 이름|varchar(45)|X|
|current_streaks|현재 연속 작성일|int|X|
|longest_streaks|최대 연속 작성일|int|X|
|day_since_created|서비스 사용일|int|X|

### 6. Inspiration 서비스가 매일 제공하는 글감 키워드
|field|속성 이름|type|null|
|------|---|---|---|
|id|오늘의 영감id|int|PK|
|word|오늘의 영감|varchar(45)|X|
</details>

## 개체 간 관계
1. 한 명의 User는 여러 Essay를 가질 수 있고, Essay는 한 명의 User에게 속한다.
2. 한 명의 유저는 User는 하나의 Record를 갖고 Record도 한 명의 User에게 속한다.
3. User는 하나의 Image를 갖지만 Image는 여러 명의 User에게 속할 수 있다.
4. User는 여러 개의 Tag를 가지며 Tag도 여러 명의 User에게 속할 수 있다.
5. 하나의 Essay는 여러 개의 Tag를 가질 수 있다.
6. 하나의 Inspiration은 여러 명의 User에게 속하고 User는 하나의 Inspiration을 갖는다.

## Database Schema
![diary_schema drawio](https://user-images.githubusercontent.com/66699849/160286287-7ccf280a-ffcf-4b20-b650-f54dcb7ee784.png)

<details>
<summary>📜테이블 생성과 외래키 제약조건 sql문</summary>

```sql
-- 1. users
CREATE TABLE `users` (
  `id` int NOT NULL AUTO_INCREMENT,
  `refresh_token` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `name` varchar(45) NOT NULL,
  `password` varchar(255) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `gender` int DEFAULT '0',
  `birthday` datetime DEFAULT CURRENT_TIMESTAMP,
  `region` varchar(45) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `refresh_token_UNIQUE` (`refresh_token`),
  UNIQUE KEY `email_UNIQUE` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 2. essays
CREATE TABLE `essays` (
    `id` INT NOT NULL AUTO_INCREMENT,
    `content` VARCHAR(255) NOT NULL,
    `user_id` INT NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `is_deleted` TINYINT NOT NULL DEFAULT '0',
    PRIMARY KEY (`id`),
    UNIQUE KEY `user_id_UNIQUE` (`user_id`),
    UNIQUE KEY `id_UNIQUE` (`id`),
    CONSTRAINT `fk_users_essays` FOREIGN KEY (`user_id`)
        REFERENCES `users` (`id`)
        ON DELETE CASCADE ON UPDATE CASCADE
)  ENGINE=INNODB DEFAULT CHARSET=UTF8MB4 COLLATE = UTF8MB4_0900_AI_CI;

-- 3. records
CREATE TABLE `records` (
  `id` int NOT NULL AUTO_INCREMENT,
  `day_since_created` int NOT NULL DEFAULT '0',
  `user_id` int NOT NULL,
  `essay_total` int NOT NULL DEFAULT '0',
  `current_streaks` int NOT NULL DEFAULT '0',
  `longest_streaks` int NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `id_UNIQUE` (`id`),
  UNIQUE KEY `user_id_UNIQUE` (`user_id`),
  CONSTRAINT `fk_users_records` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 4. tags
CREATE TABLE `tags` (
  `id` int NOT NULL AUTO_INCREMENT,
  `tag_name` varchar(45) DEFAULT NULL,
  `user_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_id_UNIQUE` (`user_id`),
  CONSTRAINT `fk_users_tags` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 5. images
CREATE TABLE `images` (
  `id` int NOT NULL AUTO_INCREMENT,
  `image_url` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 6. inspirations
CREATE TABLE `inspirations` (
  `id` int NOT NULL AUTO_INCREMENT,
  `word` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 7. user_image
CREATE TABLE `user_image` (
  `id` int NOT NULL AUTO_INCREMENT,
  `user_id` int NOT NULL,
  `image_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_id_UNIQUE` (`user_id`),
  UNIQUE KEY `image_id_UNIQUE` (`image_id`),
  CONSTRAINT `fk_images_user_image` FOREIGN KEY (`image_id`) REFERENCES `images` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `fk_users_user_image` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 8. user_inspiration
CREATE TABLE `user_inspiration` (
  `id` int NOT NULL AUTO_INCREMENT,
  `user_id` int NOT NULL,
  `inspiration_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `user_inspiration_UNIQUE` (`user_id`),
  UNIQUE KEY `inspiration_id_UNIQUE` (`inspiration_id`),
  CONSTRAINT `fk_inpirations_user_inspiration` FOREIGN KEY (`inspiration_id`) REFERENCES `inspirations` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `fk_users_user_inspiration` FOREIGN KEY (`inspiration_id`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```
</details>