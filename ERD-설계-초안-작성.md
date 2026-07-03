# ERD 설계

# ERD 설계 및 schema.sql 검토 요청

Wayne, 1팀 ERD 설계 초안과 `schema.sql` 초안을 함께 검토 요청드립니다.

아래 ERD는 API 명세 v2를 기준으로 작성했으며,  
익산 환승패스 선물하기 테마는 기존 선물하기 구조를 유지한 상태에서 상품 데이터, 발급물, 사용처, 화면 문구를 치환하는 방향으로 반영했습니다.

현재 설계는 `users`, `products`, `orders`, `gifts` 4개 테이블 기준입니다.

추가로 ERD 설계를 바탕으로 `schema.sql` 초안도 작성했기 때문에,  
ERD 문서의 테이블/컬럼/관계와 실제 SQL 스크립트가 일치하는지도 함께 검토 부탁드립니다.

### [sql 스크립트 파일]

[schema.sql](https://github.com/user-attachments/files/29625257/schema.sql)

### [sql 시각화]

<img width="1534" height="838" alt="sql 시각화 이미지" src="https://github.com/user-attachments/assets/a3dac388-5d2a-420f-befe-96b6de02ca5e" />

## 검토받고 싶은 부분

- `users`, `products`, `orders`, `gifts` 4개 테이블 구조가 M2 필수 흐름에 적절한지
- `orders`와 `gifts`를 분리한 구조가 적절한지
- 주문 1건당 선물 1건 발급 기준으로 `orders`와 `gifts`를 1:1 관계로 보는 것이 적절한지
- `gifts.receiver_id`를 유지하는 것이 적절한지
- ERD 문서의 PK 컬럼명과 SQL 스크립트의 PK 컬럼명을 어떤 방식으로 통일하는 것이 좋을지
- 상태값(`payment_status`, `status`)을 DB 제약으로 관리할지, 구현 로직에서 관리해도 되는지
- 익산 환승패스 관련 추가 컬럼 없이 `description`, `category`, `brand_name`, `barcode` 계열 필드로 처리해도 M2 범위에 충분한지

## 작성 기준
* **API 설계서 선(先) 검토 원칙:** API 명세서의 요청(Request) 및 응답(Response) 데이터를 기반으로 저장해야 할 필수 엔티티와 속성을 먼저 식별한 후 테이블 구조를 확정합니다.
* **명명 규칙 (Naming Convention):** API의 논리 데이터 이름(카멜 케이스, 예: `birthDate`, `productId`)을 실제 DB 물리 설계 표준인 **스네이크 케이스(snake_case, 예: `birth_date`, `product_id`)**로 변환하여 적용합니다.
* **데이터 영속성 및 상태 제어:** 실물 거래 및 선물 발급의 무결성을 보장하기 위해 물리적 삭제 대신 **상태값(`status`) 변경** 및 **논리적 삭제(`deleted_at`)** 방식을 원칙으로 합니다.

---

## 현재 확인할 내용

> **💡 핵심 결론**
서비스 핵심 로직(`회원가입` ➔ `상품조회` ➔ `결제/선물` ➔ `바코드 사용`)을 완벽히 소화하기 위해 **`users`, `products`, `orders`, `gifts` 총 4개 테이블 구조가 최종 적합**한 것으로 확정되었습니다.

* **1. API별 필요한 데이터 확인**
  * **결론:** API 요청/응답 속성을 분석하여 4개 핵심 도메인의 필수 저장 속성을 100% 도출했습니다.
  * **회원(`users`):** 가입, 로그인, 내 정보 조회를 위한 계정 정보 (`email`, `password`, `name`, `phone` 등)
  * **상품(`products`):** 상품 목록 및 상세 조회를 위한 카탈로그 정보 (`name`, `price`, `brand_name`, `thumbnail_url` 등)
  * **주문(`orders`):** 주문 생성 및 내역 조회를 위한 결제 거래 정보 (`buyer_id`, `receiver_id`, `total_price`, `payment_status` 등)
  * **선물(`gifts`):** 바코드 조회 및 실물 사용 처리를 위한 교환권 자산 정보 (`barcode`, `status`, `expired_at`, `used_at` 등)

* **2. `users`, `products`, `orders`, `gifts` 테이블 필요 여부 검토**
  * **결론:** 4개 엔티티는 데이터의 생명주기(Lifecycle)와 변경 시점이 서로 다르므로 **정규화(3NF) 관점에서 4개 테이블로 분리하는 것이 필수적**입니다.
  * **상세 근거:** 상품 가격이나 설명이 변경되더라도, 과거 구매했던 주문 내역과 이미 발급된 기프티콘의 데이터 무결성은 독립적으로 유지되어야 합니다.

* **3. `orders`와 `gifts` 역할 구분**
  * **결론:** **`orders`는 '결제 행위(Transaction)'**를, **`gifts`는 '발급된 자산(Asset)'**을 관리하도록 역할을 엄격히 분리합니다.
  * **`orders` 테이블:** *누가, 무엇을, 얼마에 결제하여 누구에게 보냈는가?* (결제 완료 시 트랜잭션 역할 종료)
  * **`gifts` 테이블:** *발급된 바코드는 무엇이며, 현재 매장에서 사용 가능한 상태인가?* (지속적인 사용 상태 모니터링)

* **4. 선물 사용 상태를 어떤 테이블에서 관리할지 검토**
  * **결론:** 선물 사용 상태(`unused` / `used`)와 사용 일시(`used_at`)는 **`gifts` 테이블에서 전담 관리**합니다.
  * **상세 근거:** `orders`는 결제 상태(`paid`)만 관리하며, 오프라인 매장에서 바코드를 찍어 사용하는 교환 로직은 `gifts` 테이블의 상태값을 변경(`PATCH /api/gifts/{id}/use`)하여 처리합니다.

* **5. M2 필수 흐름에 필요한 최소 테이블 범위 확정**
  * **결론:** 장바구니, 포인트, 결제 PG 연동 로그 등 부가 기능 테이블은 과감히 제외하고, 요구사항을 완벽히 만족하는 **최소·최적의 4개 테이블로 개발 범위를 최종 확정**합니다.

---

## 산출물

### 1. 핵심 테이블 목록
* **`users` (사용자):** 회원 계정, 인증 정보 및 사용자 프로필 관리
* **`products` (상품):** 판매/선물 대상 기프티콘 상품 상세 정보 관리
* **`orders` (주문):** 상품 구매 및 선물하기 결제 트랜잭션 내역 관리
* **`gifts` (선물/교환권):** 수신자에게 발급된 개별 모바일 교환권 및 바코드 소진 상태 관리

---

### 2. 테이블별 주요 컬럼

#### ① `users` (사용자 테이블)
* **역할 요약:** 이메일 기반 로그인 및 선물 송·수신 주체를 식별하는 마스터 테이블입니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`user_id`** | BIGINT | PK, Auto Increment | `1` | 사용자 고유 식별자 |
| **`email`** | VARCHAR(100) | NOT NULL, Unique | `"test@test.kr"` | 로그인 이메일 (중복 가입 불가) |
| **`password`** | VARCHAR(255) | NOT NULL | `"$2a$10$..."` | 해시(Hash) 암호화된 비밀번호 |
| **`name`** | VARCHAR(50) | NOT NULL | `"홍길동"` | 실명 또는 사용자 닉네임 |
| **`phone`** | VARCHAR(20) | NOT NULL | `"010-1234-5678"` | 휴대전화 번호 |
| **`birth_date`** | DATE | NULL | `"2000-01-01"` | 생년월일 |
| **`gender`** | CHAR(1) | NULL | `"M"` | 성별 (`M` / `F`) |
| **`created_at`** | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 계정 생성 일시 |
| **`updated_at`** | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 정보 최종 수정 일시 |
| **`deleted_at`** | DATETIME | NULL | `NULL` | 탈퇴 일시 (NULL이면 활성 계정) |

#### ② `products` (상품 테이블)
* **역할 요약:** 커피, 음료 등 서비스에서 판매되는 상품의 가격 및 제휴 브랜드 정보를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`product_id`** | BIGINT | PK, Auto Increment | `1` | 상품 고유 식별자 |
| **`name`** | VARCHAR(100) | NOT NULL | `"아메리카노"` | 상품명 |
| **`price`** | INT | NOT NULL | `4500` | 판매 단가 (원화 기준) |
| **`description`** | TEXT | NULL | `"진한 에스프레소..."` | 상품 상세 설명 |
| **`category`** | VARCHAR(50) | NOT NULL | `"coffee"` | 카테고리 분류 |
| **`brand_name`** | VARCHAR(50) | NOT NULL | `"메가MGC커피"` | 제휴 브랜드명 |
| **`thumbnail_url`** | VARCHAR(255) | NOT NULL | `"/image/ame.jpg"` | 상품 대표 썸네일 경로 |
| **`created_at`** | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 상품 등록 일시 |

#### ③ `orders` (주문 테이블)
* **역할 요약:** 구매자(`buyer_id`)와 수신자(`receiver_id`)를 명시하여 결제 트랜잭션과 선물 메시지를 기록합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`order_id`** | BIGINT | PK, Auto Increment | `1` | 주문 고유 식별자 |
| **`buyer_id`** | BIGINT | FK (`users.user_id`) | `1` | 상품을 구매(결제)한 사용자 ID |
| **`receiver_id`** | BIGINT | FK (`users.user_id`) | `1` | 선물을 받는 수신자 ID |
| **`product_id`** | BIGINT | FK (`products.product_id`) | `1` | 구매 상품 ID |
| **`total_price`** | INT | NOT NULL | `4500` | 최종 결제 금액 |
| **`payment_status`**| VARCHAR(20) | NOT NULL | `"paid"` | 결제 상태 (`paid`, `canceled`) |
| **`gift_message`** | VARCHAR(255) | NULL | `"생일 축하해!"` | 선물 첨부 축하 메시지 |
| **`created_at`** | DATETIME | NOT NULL | `2026-07-03 11:15:00` | 주문/결제 완료 일시 |

#### ④ `gifts` (선물/기프티콘 테이블)
* **역할 요약:** 주문을 통해 수신자에게 발급된 실물 바코드 번호와 오프라인 사용 여부를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| **`gift_id`** | BIGINT | PK, Auto Increment | `1` | 교환권 고유 식별자 |
| **`order_id`** | BIGINT | FK (`orders.order_id`), UK | `1` | 연관된 원본 주문 ID (1:1 매핑) |
| **`receiver_id`** | BIGINT | FK (`users.user_id`) | `1` | 실제 교환권 소유자(수신자) ID |
| **`product_id`** | BIGINT | FK (`products.product_id`) | `1` | 교환 대상 상품 ID |
| **`barcode`** | VARCHAR(50) | NOT NULL, Unique | `"8800000000001"`| 13자리 고유 바코드 번호 |
| **`barcode_image_url`**| VARCHAR(255)| NOT NULL | `"/barcode/1.png"`| 생성된 바코드 이미지 URL |
| **`status`** | VARCHAR(20) | NOT NULL | `"unused"` | 사용 상태 (`unused`, `used`) |
| **`expired_at`** | DATETIME | NOT NULL | `2027-07-03 11:20:00` | 유효기간 만료 일시 |
| **`used_at`** | DATETIME | NULL | `NULL` | 실제 매장 사용 일시 |
| **`created_at`** | DATETIME | NOT NULL | `2026-07-03 11:20:00` | 교환권 발급 일시 |

---

### 3. 테이블 간 관계

* **`users` ↔ `orders` (1:N):** 유저 1명은 여러 번 구매(`buyer_id`)하거나 여러 번 선물 받을(`receiver_id`) 수 있습니다.
* **`products` ↔ `orders` / `gifts` (1:N):** 상품 1종류는 다수의 주문 및 교환권 내역으로 생성됩니다.
* **`orders` ↔ `gifts` (1:1):** 결제가 완료된 주문 1건당 정확히 1개의 기프티콘이 발급되어 1:1로 엄격히 매핑됩니다.

```text
+-------------------+       +--------------------+
|       users       |       |      products      |
+-------------------+       +--------------------+
| user_id (PK)      |<---+  | product_id (PK)    |<---+
| email (UK)        |    |  | name               |    |
+-------------------+    |  +--------------------+    |
  ^               ^      |    ^                       |
  | (buyer)       |      |    |                       |
  | 1:N           | 1:N  |    | 1:N                   | 1:N
+-------------------+    |  +--------------------+    |
|      orders       |    |  |       gifts        |    |
+-------------------+    |  +--------------------+    |
| order_id (PK)     |    +--| receiver_id (FK)   |    |
| buyer_id (FK)     |-------| order_id (FK)      |    |
| product_id (FK)   |  1:1  | product_id (FK)    |----+
| total_price       |       | barcode (UK)       |
+-------------------+       +--------------------+