# ERD (Entity Relationship Diagram)

이 문서는 프로젝트의 주요 엔티티와 그들 간의 관계를 나타내는 ERD(Entity Relationship Diagram)를 설명합니다.

## 클래스 다이어그램

<img width="478" alt="coing" src="https://github.com/user-attachments/assets/b75c9c86-5cd6-489d-aa15-4defc6a31385" />


## 테이블 구조

### `bookmark` 테이블

| 컬럼 이름     | 데이터 타입    | 설명             |
|---------------|----------------|------------------|
| created_at    | datetime(6)    | 북마크 생성 시간  |
| modified_at   | datetime(6)    | 북마크 수정 시간  |
| market_id     | varchar(255)   | 마켓 ID          |
| user_id       | binary(16)     | 사용자 ID        |
| bookmark_id   | bigint         | 북마크 ID         |

### `market` 테이블

| 컬럼 이름     | 데이터 타입    | 설명             |
|---------------|----------------|------------------|
| english_name  | varchar(255)   | 마켓 영어 이름    |
| korean_name   | varchar(255)   | 마켓 한국어 이름  |
| created_at    | datetime(6)    | 마켓 생성 시간    |
| modified_at   | datetime(6)    | 마켓 수정 시간    |
| market_id     | varchar(255)   | 마켓 ID          |

### `member` 테이블

| 컬럼 이름     | 데이터 타입    | 설명             |
|---------------|----------------|------------------|
| authority     | tinyint        | 사용자 권한      |
| email         | varchar(255)   | 사용자 이메일    |
| user_name     | varchar(255)   | 사용자 이름      |
| password      | varchar(255)   | 사용자 비밀번호  |
| verified      | tinyint(1)     | 인증 여부        |
| created_at    | datetime(6)    | 사용자 생성 시간 |
| modified_at   | datetime(6)    | 사용자 수정 시간 |
| user_id       | binary(16)     | 사용자 ID        |


## 관계
- `bookmark`는 `market`에 대해 `market_id`를 통해 연관됩니다.
- `bookmark`는 `member`에 대해 `user_id`를 통해 연관됩니다.
