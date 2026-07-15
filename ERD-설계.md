# ERD 설계

## 설계 기준

- **API 중심 설계(API-First Design):** REST API 명세서의 Request와 Response를 분석하여 영속적으로 저장해야 하는 데이터를 기준으로 엔티티와 속성을 도출했습니다.
- **M2 필수 흐름 기준:** 회원가입 → 상품 조회 → 주문 생성 → 환승패스 발급 → 선물함 조회 → QR/바코드 사용까지 이어지는 핵심 기능을 지원하도록 설계했습니다.
- **익산 환승패스 테마 반영:** 기존 카카오 선물하기 구조를 유지하면서 상품, 발급물, 사용처 등을 익산 철도·버스 연계교통 환승패스 서비스에 맞게 적용했습니다.
- **제외 범위:** 실제 PG 결제, 외부 QR 인증, 실시간 교통 정보, 포인트, 쿠폰, 후기, 검색 기능 등은 M2 범위에서 제외했습니다.
- **명명 규칙:** API의 논리 데이터는 camelCase, 데이터베이스 컬럼은 snake_case를 기준으로 설계했습니다.

---

## API 분석 기반 ERD 설계 결과

> **핵심 결론**  
> API 명세서를 분석한 결과, M2 핵심 흐름인 **회원가입 → 상품 조회 → 주문 생성 → 환승패스 발급 → 선물함 조회 → QR/바코드 사용**을 구현하기 위해 `users`, `products`, `orders`, `gifts` 총 4개의 핵심 엔티티로 설계했습니다.

### 1. API별 필요한 데이터 확인

REST API의 Request Body와 Response Body를 분석하여 데이터베이스에 영속적으로 저장해야 하는 데이터를 도출했습니다.

단순 응답용 데이터나 계산 가능한 값은 저장하지 않고, 서비스 운영에 필요한 핵심 데이터만 테이블로 설계했습니다.

| API | 사용 테이블 | 저장 목적 |
| --- | --- | --- |
| 회원가입 / 로그인 | `users` | 사용자 계정 및 인증 정보 관리 |
| 상품 목록 / 상세 조회 | `products` | 환승패스 상품 정보 관리 |
| 주문 생성 | `orders` | 주문 및 결제 정보 관리 |
| 선물 조회 / 선물 사용 | `gifts` | 발급된 QR·바코드 및 사용 상태 관리 |

---

### 2. 4개 테이블로 분리한 이유

REST API의 역할과 데이터의 생명주기를 기준으로 엔티티를 분리했습니다.

- `users` : 회원가입, 로그인, 내 정보 조회를 위한 사용자 정보 관리
- `products` : 상품 목록 및 상세 조회를 위한 상품 정보 관리
- `orders` : 주문 생성 및 주문 이력 관리
- `gifts` : 발급된 환승패스와 QR/바코드 사용 상태 관리

각 API가 관리하는 데이터의 책임과 변경 시점이 서로 다르므로 4개의 독립된 테이블로 설계했습니다.

---

### 3. `orders`와 `gifts` 역할 구분

`POST /api/orders` API는 주문 생성과 동시에 환승패스를 발급하지만, 주문 정보와 발급물은 역할이 다르므로 별도의 테이블로 관리합니다.

| 테이블 | 역할 |
| --- | --- |
| `orders` | 구매자, 수신자, 상품, 주문 금액 등 주문 생성 기록 관리 |
| `gifts` | 주문 완료 후 발급되는 QR/바코드와 사용 상태 관리 |

즉, `orders`는 주문 이력을 관리하고, `gifts`는 실제 선물함에서 사용하는 환승패스 발급물을 관리합니다.

---

### 4. 환승패스 사용 상태 관리

환승패스 사용 여부는 `gifts` 테이블에서 관리합니다.

- `gifts.status` : `unused`, `used` 상태 관리
- `gifts.used_at` : 실제 사용 처리 시각 기록
- `PATCH /api/gifts/{id}/use` 호출 시 `gifts` 테이블만 변경

주문(`orders`)은 생성된 거래 기록을 유지하며, 실제 QR/바코드 사용 여부는 `gifts`에서 별도로 관리하도록 설계했습니다.

---

### 5. M2 범위에서 제외한 테이블

다음 기능은 API 명세(M2)에 포함되지 않아 별도의 엔티티로 설계하지 않았습니다.

- 실제 결제(PG) 연동 로그
- 포인트
- 쿠폰
- 찜
- 후기
- 검색
- 실시간 교통 정보
- 외부 QR 인증 기록

---

## SQL 시각화

<img width="1431" height="869" alt="Untitled" src="https://github.com/user-attachments/assets/b4561eb5-169f-48fe-83c0-e11a18a9f79a" />

---

## 산출물

### 1. 핵심 테이블 목록

| 테이블 | 역할 |
| --- | --- |
| `users` | 회원 계정, 인증 정보 및 환승패스 송·수신 주체 관리 |
| `products` | 환승패스 상품 정보 관리 |
| `orders` | 주문 생성 기록 및 수신자 정보 관리 |
| `gifts` | 발급된 환승패스 QR/바코드와 사용 상태 관리 |

---

## 2. 테이블별 주요 컬럼

### ① `users` 사용자 테이블

**역할 요약:** 로그인 및 환승패스 송·수신 주체를 식별하는 사용자 테이블입니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, Auto Increment | `1` | 사용자 고유 식별자 |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE | `"test@test.kr"` | 로그인 이메일 |
| `password` | VARCHAR(255) | NOT NULL | `"$2a$10$..."` | 해시 처리된 비밀번호 |
| `name` | VARCHAR(50) | NOT NULL | `"홍길동"` | 사용자 이름 |
| `phone` | VARCHAR(20) | NOT NULL | `"010-1234-5678"` | 휴대전화 번호 |
| `birth_date` | DATE | NULL | `"2000-01-01"` | 생년월일 |
| `gender` | VARCHAR(10) | NULL | `"M"` | 성별 |
| `created_at` | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 계정 생성 일시 |
| `updated_at` | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 정보 수정 일시 |
| `deleted_at` | DATETIME | NULL | `NULL` | 탈퇴 또는 삭제 처리 일시 |

### ② `products` 환승패스 상품 테이블

**역할 요약:** 익산 환승패스 상품의 이름, 가격, 설명, 운영 기관 정보를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, Auto Increment | `1` | 상품 고유 식별자 |
| `name` | VARCHAR(255) | NOT NULL | `"익산 시내버스 1일권"` | 환승패스 상품명 |
| `price` | INT | NOT NULL | `5000` | 판매 금액 |
| `description` | TEXT | NULL | `"익산역 도착 후 시내버스 탑승 시 사용할 수 있는 1일권"` | 상품 상세 설명 |
| `thumbnail_url` | VARCHAR(255) | NOT NULL | `"/image/pass/day-pass.png"` | 상품 대표 이미지 경로 |
| `category` | VARCHAR(50) | NOT NULL | `"day_pass"` | 환승패스 종류 구분 |
| `brand_name` | VARCHAR(100) | NOT NULL | `"익산시 교통"` | 운영 기관 |
| `created_at` | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 상품 등록 일시 |
| `updated_at` | DATETIME | NOT NULL | `2026-07-01 09:00:00` | 상품 수정 일시 |

### ③ `orders` 주문 테이블

**역할 요약:** 구매자의 주문 정보와 선물 대상 정보를 저장하는 테이블입니다.

회원 선물뿐 아니라 비회원 문자 선물도 지원하기 위해 수신자 Snapshot 정보를 함께 저장합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, Auto Increment | `1` | 주문 고유 식별자 |
| `buyer_id` | BIGINT | FK (`users.id`) | `1` | 주문 생성 사용자 |
| `receiver_id` | BIGINT | FK (`users.id`), NULL 가능 | `1` | 가입 수신자 ID |
| `receiver_phone` | VARCHAR(20) | NULL | `"010-1111-2222"` | 수신자 전화번호 Snapshot |
| `receiver_name` | VARCHAR(50) | NULL | `"김철수"` | 수신자 이름 Snapshot |
| `product_id` | BIGINT | FK (`products.id`) | `1` | 주문 상품 ID |
| `total_price` | INT | NOT NULL | `5000` | 최종 결제 금액 |
| `payment_status` | VARCHAR(20) | NOT NULL | `"paid"` | 주문 상태 |
| `gift_message` | TEXT | NULL | `"익산 도착하면 사용해!"` | 선물 메시지 |
| `created_at` | DATETIME | NOT NULL | `2026-07-03 11:15:00` | 주문 생성 일시 |
| `updated_at` | DATETIME | NOT NULL | `2026-07-03 11:15:00` | 주문 수정 일시 |

### ④ `gifts` 발급된 환승패스/QR 테이블

**역할 요약:** 주문 완료 후 발급되는 모바일 교환권과 사용 상태를 관리합니다.

| 컬럼명 | 데이터 타입 | 제약 조건 | 예시 데이터 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | BIGINT | PK, Auto Increment | `1` | 발급된 환승패스 고유 식별자 |
| `order_id` | BIGINT | FK (`orders.id`), UNIQUE | `1` | 연결된 주문 ID |
| `receiver_id` | BIGINT | FK (`users.id`), NULL 가능 | `1` | 실제 소유자 ID |
| `product_id` | BIGINT | FK (`products.id`) | `1` | 발급 대상 상품 |
| `barcode` | VARCHAR(50) | NOT NULL, UNIQUE | `"IKSANPASS202607030001"` | QR/바코드 번호 |
| `barcode_image_url` | VARCHAR(255) | NOT NULL | `"/barcode/iksan-pass-1.png"` | QR/바코드 이미지 |
| `status` | VARCHAR(20) | NOT NULL | `"unused"` | 사용 상태 |
| `expired_at` | DATETIME | NOT NULL | `2026-07-04 23:59:59` | 만료 일시 |
| `used_at` | DATETIME | NULL | `NULL` | 실제 사용 시각 |
| `created_at` | DATETIME | NOT NULL | `2026-07-03 11:20:00` | 발급 일시 |
| `updated_at` | DATETIME | NOT NULL | `2026-07-03 11:20:00` | 상태 수정 일시 |

---

## 3. 테이블 간 관계

| 관계 | 설명 |
| --- | --- |
| `users` ↔ `orders` | 사용자 1명은 여러 개의 주문을 생성할 수 있습니다. |
| `users` ↔ `gifts` | 사용자 1명은 여러 개의 환승패스를 받을 수 있습니다. 비회원 선물은 `receiver_id = NULL`로 저장됩니다. |
| `products` ↔ `orders` | 상품 1개는 여러 주문에 포함될 수 있습니다. |
| `products` ↔ `gifts` | 상품 1개는 여러 발급 내역과 연결될 수 있습니다. |
| `orders` ↔ `gifts` | 주문 생성 시 교환권이 발급되며, `order_id UNIQUE`를 통해 1:1 관계를 보장합니다. |

```text
+-----------+              +------------+
|   users   |              |  products  |
+-----+-----+              +-----+------+
      |                          |
      | 1                        | 1
      |                          |
      | N                        | N
+-----v--------------------------v-----+
|               orders                 |
| buyer_id                             |
| receiver_id (NULL 가능)              |
| receiver_name                        |
| receiver_phone                       |
+------------------+-------------------+
                   |
                   | 1
                   |
                   | 1 (UNIQUE)
+------------------v-------------------+
|                gifts                 |
| order_id                             |
| receiver_id (NULL 가능)              |
| barcode                              |
| status                               |
+--------------------------------------+
```

```/*
 * 파일명: db/schema.sql
 * 목적: 카카오톡 선물하기 클론 프로젝트 (M2 마일스톤) 데이터베이스 생성 스크립트
 * 특징: 
 * - API 명세서의 요청/응답 JSON 파라미터를 물리 DB 표준인 snake_case로 100% 일치시켰습니다.
 * - orders 테이블에서 결제 상태(payment_status) 및 구매자/수신자 정보를 통합 관리합니다.
 * - gifts 테이블은 중복 데이터를 방지하기 위해 order_id와 1:1 매핑되며, 실제 매장에서 사용하는 바코드 상태(status, used_at)를 전담 제어합니다.
 
 * 구조적 흐름: 부모-자식 의존성 (schema.sql) 테이블을 생성(CREATE)하고 삭제(DROP)하는 순서는 외래키(FK)로 연결된 족보(부모-자식 관계)의 규칙을 철저하게 따랐습니다.
 
 * 삭제 흐름 (자식 ➡️ 부모 순서)
 * - 테이블을 지울 때는 자식부터 지워야 외래키 참조 에러가 나지 않습니다.
 * - 쿠폰(gifts) 삭제 ➡️ 영수증(orders) 삭제 ➡️ 상품(products) 및 회원(users) 삭제 순으로 DROP TABLE 코드가 맨 위에 배치되었습니다.
 
 * 생성 흐름 (부모 ➡️ 자식 순서)
 * - 테이블을 만들 때는 바탕이 되는 부모가 먼저 존재해야 합니다.
 * - 회원이 있고 상품이 있어야 ➡️ 주문/결제(orders)를 할 수 있고 ➡️ 결제가 완료되어야 ➡️ 쿠폰(gifts)이 발급되는 흐름입니다.
 * - 이 흐름에 맞춰 users, products를 먼저 CREATE하고, 마지막에 gifts를 CREATE 하도록 구성했습니다.
 */

SET NAMES utf8mb4;

-- [초기화] 기존 테이블이 있다면 자식 테이블부터 순서대로 안전하게 삭제합니다.
DROP TABLE IF EXISTS gifts;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS users;


-- ============================================================================
-- [1] 회원 테이블 (users)
-- ============================================================================
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,                 -- 회원 고유 번호 (API: userId)
    email VARCHAR(100) NOT NULL UNIQUE,                   -- 로그인 이메일 (API: email, UNIQUE)
    password VARCHAR(255) NOT NULL,                       -- 암호화된 비밀번호 (API: password)
    name VARCHAR(50) NOT NULL,                            -- 사용자 실명/이름 (API: name)
    phone VARCHAR(20) NOT NULL,                           -- 연락처 (API: phone)
    birth_date DATE NULL,                                 -- 생년월일 (API: birthDate)
    gender VARCHAR(10) NULL,                              -- 성별 (API: gender, 예: M, F)
    
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 가입 일시 (API: createdAt)
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP, -- 정보 수정 일시 (API: updatedAt)
    deleted_at DATETIME NULL                              -- 소프트 딜리트용 시간 기록 (API: deletedAt)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='사용자 계정 및 프로필 정보';


-- ============================================================================
-- [2] 상품 테이블 (products)
-- ============================================================================
CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,                 -- 상품 고유 번호 (API: productId)
    name VARCHAR(255) NOT NULL,                           -- 상품명 (API: name)
    price INT NOT NULL,                                   -- 판매 가격 (API: price)
    description TEXT NULL,                                -- 상품 상세 설명 (API: description)
    thumbnail_url VARCHAR(255) NOT NULL,                  -- 대표 썸네일 이미지 경로 (API: thumbnailUrl)
    category VARCHAR(50) NOT NULL,                        -- 카테고리 (API: category)
    brand_name VARCHAR(100) NOT NULL,                     -- 브랜드명/운영기관 (API: brandName)
    
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 등록 일시 (프론트 응답 제외, DB 내부 관리용)
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP -- 수정 일시 (프론트 응답 제외, DB 내부 관리용)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='선물 및 판매 상품 카탈로그';


-- ============================================================================
-- [3] 주문 테이블 (orders)
-- ============================================================================
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,                 -- 주문 고유 번호 (API: orderId)
    
    buyer_id BIGINT NOT NULL,                             -- 결제자 ID (API 응답 내 buyer.userId)
    receiver_id BIGINT NULL,                              -- 가입 수신자 ID, 비회원 문자 선물은 NULL
    receiver_phone VARCHAR(20) NULL,                      -- 문자 선물 수신 번호 스냅샷, 구버전 주문은 NULL 가능
    receiver_name VARCHAR(50) NULL,                       -- 주문 당시 수신자 이름 스냅샷
    product_id BIGINT NOT NULL,                           -- 구매 상품 번호 (API: productId)
    
    total_price INT NOT NULL,                             -- 최종 결제 금액 (API: totalPrice)
    payment_status VARCHAR(20) NOT NULL DEFAULT 'paid',   -- 결제 상태 (API: paymentStatus)
    gift_message TEXT NULL,                               -- 선물 축하 메시지 카드 내용 (API: giftMessage)
    
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 주문/결제 완료 일시 (API: createdAt)
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_orders_buyer (buyer_id),
    INDEX idx_orders_receiver (receiver_id),
    
    FOREIGN KEY (buyer_id) REFERENCES users(id) ON DELETE RESTRICT,
    FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE RESTRICT,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='상품 구매 및 선물하기 결제 트랜잭션 영수증';


-- ============================================================================
-- [4] 선물/교환권 테이블 (gifts)
-- ============================================================================
CREATE TABLE gifts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,                 -- 쿠폰 고유 번호 (API: giftId)
    
    order_id BIGINT NOT NULL UNIQUE,                      -- 원본 주문 ID (1:1 매핑)
    receiver_id BIGINT NULL,                              -- 가입 수신자 ID, 비회원 문자 선물은 NULL
    product_id BIGINT NOT NULL,                           -- 교환할 상품 ID (API 조회용)
    
    barcode VARCHAR(50) NOT NULL UNIQUE,                  -- 매장 포스기 바코드 번호 (API: barcode)
    barcode_image_url VARCHAR(255) NOT NULL,              -- 바코드 이미지 경로 (API: barcodeImageUrl)
    
    status VARCHAR(20) NOT NULL DEFAULT 'unused',         -- 쿠폰 사용 상태 (unused -> used)
    expired_at DATETIME NOT NULL,                         -- 유효기간 만료 일시 (API: expiredAt)
    used_at DATETIME NULL DEFAULT NULL,                   -- 매장 사용 완료 일시 (API: usedAt)
    
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP, -- 쿠폰 발급 일시 (API: createdAt)
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_receiver_status (receiver_id, status),
    
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT,
    FOREIGN KEY (receiver_id) REFERENCES users(id) ON DELETE RESTRICT,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='수신자에게 발급된 모바일 교환권 및 소진 상태 관리';

```