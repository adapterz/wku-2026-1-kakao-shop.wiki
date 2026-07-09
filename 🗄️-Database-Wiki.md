# 🗄️ 데이터베이스 스키마 명세서

본 문서는 익산 환승패스 기반 카카오 선물하기 쇼핑몰 프로젝트의 **데이터베이스 모델링, 테이블 상세 설계 및 초기 인프라 구축 가이드**를 다룹니다.

---

## 📑 문서 목적

> **[요약] ERD 테이블 설계 반영 및 백엔드 API와의 데이터 정합성 확정을 위한 명세서**
* 백엔드(BE) 및 프론트엔드(FE) 개발 시 참조할 실제 MySQL 데이터베이스 테이블 구조 정의
* 외래키(FK) 제약조건 및 보안 암호화 규칙의 사전 공유를 통한 데이터 무결성 확보
* 프로젝트 초기 인프라 구축 및 데이터베이스 운영 기준 문서화

---

## 1. 데이터베이스 공통 규칙

> **[요약] 데이터 정합성 및 인프라 보안을 위한 핵심 제약 조건**
* **명명 규칙(Naming Convention)** : 데이터베이스, 테이블, 컬럼명은 모두 소문자 기반의 스네이크 케이스(`snake_case`)를 사용합니다.
* **비밀번호 암호화** : `users` 테이블의 비밀번호는 평문 저장을 금지하며 **Bcrypt** 단방향 해시값만 저장합니다.
* **입력값 검증** : SQL Injection 방지를 위해 Prepared Statement(파라미터 바인딩) 방식을 사용합니다.

---

## 2. 전체 테이블 목록 (Table Overview)

> **[요약] 서비스에서 사용하는 핵심 데이터 테이블 구성**

| 분류 | 기능 | 테이블명 | 주요 데이터 | M2 여부 |
| :--- | :--- | :--- | :--- | :--- |
| 회원 | 회원가입/로그인 | `users` | `id`, `email`, `password`, `name`, `phone`, `birth_date`, `gender` | **필수** |
| 상품 | 상품 목록/상세 조회 | `products` | `id`, `name`, `price`, `description`, `thumbnail_url`, `category`, `brand_name` | **필수** |
| 주문 | 주문 생성/결제 MOCK | `orders` | `id`, `buyer_id`, `receiver_id`, `product_id`, `total_price`, `payment_status` | **필수** |
| 선물 | 받은 선물함/바코드 사용 | `gifts` | `id`, `order_id`, `receiver_id`, `product_id`, `barcode`, `status`, `used_at` | **필수** |

---

## 3. 테이블별 상세 필드 명세

### ① `users` (사용자 계정 및 프로필 정보)

> **[요약] 회원 계정 정보 및 인증 데이터를 관리하는 테이블**

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 회원 고유 번호 (API: `userId`) |
| `email` | VARCHAR(100) | **UNIQUE**, NOT NULL | 로그인 이메일 |
| `password` | VARCHAR(255) | NOT NULL | Bcrypt 암호화 해시값 |
| `name` | VARCHAR(50) | NOT NULL | 사용자 이름 |
| `phone` | VARCHAR(20) | NOT NULL | 연락처 |
| `birth_date` | DATE | NULL | 생년월일 |
| `gender` | VARCHAR(10) | NULL | 성별 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 가입 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |
| `deleted_at` | DATETIME | NULL | 탈퇴 일시(Soft Delete) |

### ② `products` (상품 정보)

> **[요약] 판매 상품 정보를 관리하는 테이블**
> *(💡 참고: `created_at`, `updated_at` 컬럼은 DB 내부 데이터 추적용이며, 프론트엔드 상품 조회 API 응답 시에는 제외됩니다.)*

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 상품 번호 |
| `name` | VARCHAR(255) | NOT NULL | 상품명 |
| `price` | INT | NOT NULL | 판매 가격 |
| `description` | TEXT | NULL | 상품 설명 |
| `thumbnail_url` | VARCHAR(255) | NOT NULL | 썸네일 이미지 |
| `category` | VARCHAR(50) | NOT NULL | 상품 분류 |
| `brand_name` | VARCHAR(100) | NOT NULL | 브랜드명 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 등록 일시 (API 응답 제외) |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 (API 응답 제외) |

### ③ `orders` (주문 정보)

> **[요약] 상품 구매 및 결제 정보를 관리하는 테이블**

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 주문 번호 |
| `buyer_id` | BIGINT | FK (`users.id`) | 구매자 |
| `receiver_id` | BIGINT | FK (`users.id`) | 수신자 |
| `product_id` | BIGINT | FK (`products.id`) | 상품 번호 |
| `total_price` | INT | NOT NULL | 결제 금액 |
| `payment_status` | VARCHAR(20) | DEFAULT 'paid' | 결제 상태 |
| `gift_message` | TEXT | NULL | 선물 메시지 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 주문 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |

### ④ `gifts` (모바일 교환권)

> **[요약] 주문과 1:1로 발급되는 모바일 교환권 관리 테이블**

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 교환권 번호 |
| `order_id` | BIGINT | FK (`orders.id`), UNIQUE | 주문 번호 |
| `receiver_id` | BIGINT | FK (`users.id`) | 수신자 |
| `product_id` | BIGINT | FK (`products.id`) | 상품 번호 |
| `barcode` | VARCHAR(50) | UNIQUE | 바코드 |
| `barcode_image_url` | VARCHAR(255) | NOT NULL | 바코드 이미지 |
| `status` | VARCHAR(20) | DEFAULT 'unused' | 사용 상태 |
| `expired_at` | DATETIME | NOT NULL | 만료 일시 |
| `used_at` | DATETIME | NULL | 사용 일시 |
| `created_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 발급 일시 |
| `updated_at` | DATETIME | DEFAULT CURRENT_TIMESTAMP | 수정 일시 |

---

## 4. 인프라 구축 및 세팅 가이드

> **[요약] 데이터베이스 초기 구축 및 스키마 적용 절차**

새로운 개발 환경 또는 AWS EC2 환경에서 데이터베이스를 초기화할 경우 아래 순서대로 진행합니다.

```sql
-- 1. 데이터베이스 생성
CREATE DATABASE kakao_gift;

-- 2. 데이터베이스 선택
USE kakao_gift;

-- 3. 스키마 생성
source db/schema.sql;

-- 4. 초기 데이터 삽입
source db/seed.sql;
```

---

# 5. 테크 로그 및 주요 의사결정 (Tech Log)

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
