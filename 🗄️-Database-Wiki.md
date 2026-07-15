# 🗄️ 데이터베이스 스키마 명세서

본 문서는 익산 환승패스 기반 카카오 선물하기 쇼핑몰 프로젝트의 **데이터베이스 모델링, 테이블 상세 설계 및 초기 인프라 구축 가이드**를 다룹니다.

---

## 📑 문서 목적

> **[요약] ERD 테이블 설계 반영 및 백엔드 API와의 데이터 정합성 확정을 위한 명세서**
* 백엔드(BE) 및 프론트엔드(FE) 개발 시 참조할 실제 AWS EC2 MySQL 실서버 테이블 구조 정의
* 가입 회원뿐만 아니라 **비회원(미가입자) 문자 선물하기** 및 **주문 수신자 스냅샷 보존**을 고려한 외래키(FK) 제약조건 명시
* 프로젝트 초기 인프라 구축, 데이터 무결성 확보 및 운영 기준 문서화

---

## 1. 데이터베이스 공통 규칙

> **[요약] 데이터 정합성 및 인프라 보안을 위한 핵심 제약 조건**
* **명명 규칙(Naming Convention)** : 데이터베이스, 테이블, 컬럼명은 모두 소문자 기반의 스네이크 케이스(`snake_case`)를 사용합니다. 백엔드 API 응답 시에는 `camelCase`로 변환되어 제공됩니다.
* **비밀번호 암호화** : `users` 테이블의 비밀번호는 평문 저장을 엄격히 금지하며 **Bcrypt** 단방향 해시값만 저장합니다.
* **입력값 검증** : SQL Injection 방지를 위해 Prepared Statement(파라미터 바인딩) 방식을 사용합니다.

---

## 2. 전체 테이블 목록 (Table Overview)

> **[요약] 서비스에서 사용하는 4대 핵심 데이터 테이블 구성**

| 분류 | 기능 | 테이블명 | 주요 데이터 필드 | M2/M3 여부 |
| :--- | :--- | :--- | :--- | :--- |
| **회원** | 회원가입/로그인 | `users` | `id`, `email`, `password`, `name`, `phone`, `birth_date`, `gender` | **필수** |
| **상품** | 상품 목록/상세 조회 | `products` | `id`, `name`, `price`, `description`, `thumbnail_url`, `category`, `brand_name` | **필수** |
| **주문** | 주문 생성/영수증 보존 | `orders` | `id`, `buyer_id`, `receiver_id`, **`receiver_phone`**, **`receiver_name`**, `product_id`, `total_price` | **필수** |
| **선물** | 받은 선물함/바코드 사용 | `gifts` | `id`, `order_id`, `receiver_id`, `product_id`, `barcode`, `barcode_image_url`, `status` | **필수** |

---

## 3. 테이블별 상세 필드 명세

> 💡 **기준:** AWS EC2 운영 서버(`ap-southeast-2`) MySQL `kakao_gift` 데이터베이스 구조 기준

### ① `users` (사용자 계정 및 프로필 정보)

> **[요약] 회원 계정 정보 및 인증 데이터를 관리하는 테이블**

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 회원 고유 식별 번호 (API: `userId`) |
| `email` | VARCHAR(100) | **UNIQUE**, NOT NULL | 로그인 이메일 아이디 (중복 가입 방지) |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt 암호화 해시값 |
| `name` | VARCHAR(50) | NOT NULL | 사용자 실명 또는 화면 닉네임 |
| `phone` | VARCHAR(20) | NOT NULL | 연락처 번호 |
| `birth_date` | DATE | NULL | 생년월일 |
| `gender` | VARCHAR(10) | NULL | 성별 (`M` / `F`) |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 계정 생성 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 정보 수정 일시 (ON UPDATE) |
| `deleted_at` | DATETIME | NULL | 탈퇴 일시 (Soft Delete 적용) |

<br>

### ② `products` (상품 정보)

> **[요약] 익산 특화 연계교통 환승패스 상품 정보를 관리하는 테이블 (18개 시드 구성)**
> *(💡 참고: `created_at`, `updated_at` 컬럼은 DB 내부 데이터 관리용이며, 프론트엔드 상품 조회 API 응답 시에는 제외됩니다.)*

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 상품 고유 번호 |
| `name` | VARCHAR(255) | NOT NULL | 상품 공식 노출 명칭 |
| `price` | INT | NOT NULL | 판매 단가 (원) |
| `description` | TEXT | NULL | 상품 상세 안내 문구 |
| `thumbnail_url` | VARCHAR(255) | NOT NULL | 대표 썸네일 이미지 URL |
| `category` | VARCHAR(50) | NOT NULL | 상품 분류 코드 (`daily_pass` 등) |
| `brand_name` | VARCHAR(100) | NOT NULL | 브랜드 및 운영기관 (`익산시` 등) |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 등록 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |

<br>

### ③ `orders` (주문 정보 및 수신자 스냅샷)

> **[요약] 상품 구매 트랜잭션 영수증 및 주문 시점 수신자 스냅샷 보존 테이블**
> *(💡 특징: 비회원 문자 선물하기를 위해 `receiver_id`에 `NULL`을 허용하며, 결제 당시의 수신자 이름/전화번호를 독립 저장합니다.)*

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 주문 고유 번호 (영수증 단위 ID) |
| `buyer_id` | BIGINT | FK (`users.id`), NOT NULL | 결제를 수행한 구매자 회원 ID |
| `receiver_id` | BIGINT | FK (`users.id`), **NULL 허용** | 가입 수신자 ID. **비회원 선물은 `NULL`** |
| `receiver_phone`| VARCHAR(20) | **NULL 허용** | **[스냅샷]** 주문 당시 문자 수신 번호 |
| `receiver_name` | VARCHAR(50) | **NULL 허용** | **[스냅샷]** 주문 당시 수신자 이름/별명 |
| `product_id` | BIGINT | FK (`products.id`), NOT NULL | 구매 상품 번호 |
| `total_price` | INT | NOT NULL | 결제 금액 |
| `payment_status`| VARCHAR(20) | DEFAULT 'paid' | 결제 처리 상태 |
| `gift_message` | TEXT | NULL | 선물 축하 메시지 카드 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 주문 및 결제 완료 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |

<br>

### ④ `gifts` (모바일 교환권 및 매장 바코드)

> **[요약] 주문과 1:1로 발급되는 수신자 교환권 및 실시간 바코드 관리 테이블**
> *(💡 특징: `order_id`에 `UNIQUE` 조건을 걸어 중복 발급을 차단하며, 스마트폰 조회용 실시간 QR 링크를 제공합니다.)*

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 교환권 고유 번호 |
| `order_id` | BIGINT | FK (`orders.id`), **UNIQUE** | 연동 주문 번호 (**1:1 매핑 강제**) |
| `receiver_id` | BIGINT | FK (`users.id`), **NULL 허용** | 가입 수신자 ID. **비회원 교환권은 `NULL`** |
| `product_id` | BIGINT | FK (`products.id`), NOT NULL | 상품 번호 (빠른 조회용) |
| `barcode` | VARCHAR(50) | **UNIQUE**, NOT NULL | POS 결제용 13자리 유니크 바코드 |
| `barcode_image_url`| VARCHAR(255)| NOT NULL | 실시간 QR/바코드 이미지 리소스 URL |
| `status` | VARCHAR(20) | DEFAULT 'unused' | 사용 상태 (`unused`: 미사용, `used`: 사용됨) |
| `expired_at` | DATETIME | NOT NULL | 유효기간 만료 일시 |
| `used_at` | DATETIME | **NULL 허용** | 매장 바코드 소진(사용 완료) 일시 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 발급 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |

---

## 4. 인프라 구축 및 세팅 가이드

> **[요약] 데이터베이스 초기 구축 및 스키마 적용 절차**

AWS EC2 운영 환경 또는 신규 로컬 환경에서 데이터베이스를 초기화할 경우 아래 순서대로 진행합니다.

```sql
-- 1. 데이터베이스 생성
CREATE DATABASE kakao_gift;

-- 2. 데이터베이스 선택
USE kakao_gift;

-- 3. 스키마 생성 (테이블 외래키 의존성에 따른 순차 생성)
source db/schema.sql;

-- 4. 초기 시드 데이터 삽입 (익산 환승패스 18종 및 데모 계정)
source db/seed.sql;
---
```

## 5. 테크 로그 및 주요 의사결정 (Tech Log)

> **[요약] 데이터 정합성 확보 및 보안 강화를 위해 수행한 검증 기록**

## 5.1 데이터 무결성 검증 완료 (2026-07-09)

> **[요약] 회원가입부터 데이터베이스 저장까지 전체 데이터 흐름 검증 완료**

프론트엔드(`signup.html`) 회원가입 폼 제출부터 백엔드 Auth API를 거쳐 EC2 MySQL `users` 테이블까지 데이터가 정상적으로 저장되는 것을 확인했습니다.

### 검증 내용

- 프론트엔드 → 백엔드 API 요청 정상 처리
- 백엔드 → MySQL 데이터 저장 성공
- `users` 테이블 데이터 정상 생성 확인
- 이메일 중복 검사 정상 동작 확인
- 회원가입 전체 데이터 파이프라인 검증 완료

---

## 5.2 보안 취약점 제거

> **[요약] 사용자 비밀번호 평문 저장 방지를 위한 Bcrypt 암호화 적용**

회원가입 시 입력되는 비밀번호는 데이터베이스에 평문으로 저장하지 않고 Bcrypt 해시값으로 변환하여 저장하도록 구현했습니다.

### 적용 내용

- Bcrypt 기반 단방향 암호화 적용
- 비밀번호 평문 저장 금지
- 로그인 시 해시값 비교 방식으로 인증 수행
- 데이터베이스 유출 시 비밀번호 복호화 방지

---

## 5.3 테스트 데이터 정리

> **[요약] 테스트 과정에서 생성된 임시 데이터를 정리하여 개발 환경 초기화**

회원가입 및 데이터 연동 테스트 과정에서 생성된 임시 계정을 삭제하여 초기 데이터 상태를 유지했습니다.

### 정리 내용

- 테스트 계정(ID 4번 이후) 삭제
- 초기 시드 데이터(ID 1~3) 유지
- 외래키(FK) 참조 무결성 확인
- 개발 및 테스트 환경 데이터 일관성 유지

---
## 5.4 비회원 문자 선물 및 수신자 스냅샷 아키텍처 도입 (2026-07-15)
> **[의사결정 배경]
기존에는 가입된 회원 간에만 선물이 가능하여 서비스 확장성에 제한이 있었습니다. 또한, 수신자의 프로필 정보(users)에만 의존할 경우 수신자의 개명이나 번호 변경 시 결제 시점의 거래 기록이 변질될 위험이 존재했습니다.**


### 아키텍처 변경 및 해결 방안

- receiver_id NULL 허용 (Non-Member Gift Allow)
- 주문 시점 수신자 정보 스냅샷(Snapshot) 독립 저장
- 가입 회원 vs 비회원 처리 분기 로직 정립:

---