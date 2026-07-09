# 🗄️ 데이터베이스 스키마 명세서 (최종)

본 문서는 익산 환승패스 기반 카카오 선물하기 쇼핑몰 프로젝트의 **데이터베이스 모델링, 테이블 상세 설계 및 초기 인프라 구축 가이드**를 다룹니다.

---

## 📑 문서 목적
> **[요약] ERD 테이블 설계 반영 및 백엔드 API와의 데이터 정합성 확정을 위한 명세서 v2**
* 백엔드(BE) 및 프론트엔드(FE) 개발 시 참조할 실제 MySQL 데이터베이스 테이블 구조 정의.
* 외래키(FK) 제약조건 및 보안 암호화 규칙의 사전 공유로 데이터 유실 및 가입 충돌 방지.

---

## 1. 데이터베이스 공통 규칙
> **[요약] 데이터 정합성 및 인프라 보안을 위한 핵심 제약 조건**

* **명명 규칙 (Naming Convention):** 데이터베이스 및 테이블명, 컬럼명은 모두 소문자 기반의 스네이크 케이스(`snake_case`)를 원칙으로 합니다.
* **비밀번호 암호화:** `users` 테이블의 비밀번호 컬럼은 평문 저장을 금지하며, `Bcrypt` 해시 함수(`$2b$10$...`)를 거친 단방향 암호화 문자열만 적재합니다.
* **입력값 검증:** 데이터 무결성을 위해 SQL Injection 방어용 파라미터 바인딩(`?`) 방식을 필수로 채택합니다.

---

## 2. 전체 테이블 목록 (Table Overview)

| 분류 | 기능 | 테이블명 | 주요 데이터 | M2 여부 |
| :--- | :--- | :--- | :--- | :--- |
| 회원 | 회원가입/로그인 | `users` | `id`, `email`, `password`, `name`, `phone`, `birth_date`, `gender` | **필수** |
| 상품 | 상품 목록/상세 조회 | `products` | `id`, `name`, `price`, `description`, `thumbnail_url`, `category`, `brand_name` | **필수** |
| 주문 | 주문 생성/결제 MOCK | `orders` | `id`, `buyer_id`, `receiver_id`, `product_id`, `total_price`, `payment_status` | **필수** |
| 선물 | 받은 선물함/바코드 사용 | `gifts` | `id`, `order_id`, `receiver_id`, `product_id`, `barcode`, `status`, `used_at` | **필수** |

---

## 3. 테이블별 상세 필드 명세

### ① `users` (사용자 계정 및 프로필 정보)
> **설명:** 서비스 사용자 계정 정보 및 암호화된 인증 데이터를 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 회원 고유 번호 (API: `userId`) |
| `email` | VARCHAR(100) | **UNIQUE**, NOT NULL | 로그인 이메일 (중복 불가) |
| `password` | VARCHAR(255) | NOT NULL | **Bcrypt 암호화 해시값** 형태로 저장 |
| `name` | VARCHAR(50) | NOT NULL | 사용자 실명/이름 |
| `phone` | VARCHAR(20) | NOT NULL | 연락처 정보 |
| `birth_date` | DATE | NULL | 생년월일 (API: `birthDate`) |
| `gender` | VARCHAR(10) | NULL | 성별 (예: M, F) |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 가입 일시 |
| `updated_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP ... | 정보 수정 일시 |
| `deleted_at` | DATETIME | NULL | 소프트 딜리트(탈퇴) 시간 기록 |

### ② `products` (선물 및 판매 상품 카탈로그)
> **설명:** 익산 환승패스 테마 기반의 판매 상품 카탈로그 자원을 적재하고 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 상품 고유 번호 (API: `productId`) |
| `name` | VARCHAR(255) | NOT NULL | 패스 상품명 (예: 익산역 도착, 시내 이동 등) |
| `price` | INT | NOT NULL | 상품 판매 가격 |
| `description` | TEXT | NULL | 상품 상세 설명 |
| `thumbnail_url` | VARCHAR(255) | NOT NULL | 대표 썸네일 이미지 경로 |
| `category` | VARCHAR(50) | NOT NULL | 추천 패스, 시내버스, 관광 코스 등 분류 |
| `brand_name` | VARCHAR(100) | NOT NULL | 브랜드명 및 운영 기관 (API: `brandName`) |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 상품 등록 일시 |
| `updated_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP ... | 상품 정보 수정 일시 |

### ③ `orders` (상품 구매 및 선물하기 결제 트랜잭션 영수증)
> **설명:** 사용자가 상품을 구매한 이력 및 결제 트랜잭션 영수증을 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 주문 고유 번호 (API: `orderId`) |
| `buyer_id` | BIGINT | **FOREIGN KEY (users.id)**, NOT NULL | 결제자 ID (INDEX 지정) |
| `receiver_id` | BIGINT | **FOREIGN KEY (users.id)**, NOT NULL | 선물 수신자 ID (INDEX 지정) |
| `product_id` | BIGINT | **FOREIGN KEY (products.id)**, NOT NULL | 구매 상품 번호 |
| `total_price` | INT | NOT NULL | 최종 결제 금액 |
| `payment_status` | VARCHAR(20) | NOT NULL, DEFAULT 'paid' | 결제 상태 제어 필드 (기본값: paid) |
| `gift_message` | TEXT | NULL | 선물 축하 메시지 카드 내용 |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 주문 및 결제 완료 일시 |
| `updated_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP ... | 주문 정보 수정 일시 |

### ④ `gifts` (수신자에게 발급된 모바일 교환권 및 소진 상태 관리)
> **설명:** 주문과 1:1 매핑되어 수신자에게 발급되는 모바일 쿠폰 및 실시간 바코드 사용 상태를 전담 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 쿠폰 고유 번호 (API: `giftId`) |
| `order_id` | BIGINT | **FOREIGN KEY (orders.id), UNIQUE**, NOT NULL | 원본 주문 ID (1:1 매핑 고정) |
| `receiver_id` | BIGINT | **FOREIGN KEY (users.id)**, NOT NULL | 선물 받은 소유자 ID (조회용 INDEX 지정) |
| `product_id` | BIGINT | **FOREIGN KEY (products.id)**, NOT NULL | 교환할 상품 ID (조회용) |
| `barcode` | VARCHAR(50) | **UNIQUE**, NOT NULL | 매장 포스기 연동용 고유 바코드 번호 |
| `barcode_image_url` | VARCHAR(255) | NOT NULL | 바코드 가시화 이미지 경로 |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT 'unused' | 쿠폰 사용 상태 흐름 (`unused` ➡️ `used`) |
| `expired_at` | DATETIME | NOT NULL | 쿠폰 유효기간 만료 일시 |
| `used_at` | DATETIME | NULL, DEFAULT NULL | 매장 실사용 완료 일시 (사용 전엔 NULL) |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 쿠폰 발급 일시 |
| `updated_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP ... | 쿠폰 상태 변경 일시 |

---

## 4. 인프라 구축 및 세팅 가이드
> **[요약] 외래키 참조 의존성 충돌 방지를 위한 빌드 순서 정의**

새로운 인프라 환경(로컬 또는 AWS EC2)에 데이터베이스를 배포하거나 초기화할 때는 테이블 간 의존성으로 인해 반드시 아래 순서대로 스크립트를 빌드해야 합니다.

```sql
-- 1. 데이터 무결성 검증 완료 (2026-07-09)
프론트엔드(signup.html) 폼 제출부터 백엔드 Auth API를 거쳐 EC2 MySQL users 테이블까지 끊김 없는 데이터 파이프라인 연동 확인.

-- 2. 스키마 로드 (테이블 및 FK 제약조건 우선 생성 - 부모 테이블 순 생성)
source db/schema.sql;

-- 3. 데이터 적재 (테스트 유저 및 익산 환승패스 초기 상품 18개 주입)
source db/seed.sql;

---

## 5. 테크 로그 및 주요 의사결정 (Tech Log)
> **[요약]데이터 정합성 방어 및 보안 검증 기록**

새로운 인프라 환경(로컬 또는 AWS EC2)에 데이터베이스를 배포하거나 초기화할 때는 테이블 간 의존성으로 인해 반드시 아래 순서대로 스크립트를 빌드해야 합니다.

```sql
-- 1. 가상 환경 내 MySQL 접속 및 데이터베이스 생성
프론트엔드(signup.html) 폼 제출부터 백엔드 Auth API를 거쳐 EC2 MySQL users 테이블까지 끊김 없는 데이터 파이프라인 연동 확인.

-- 2. 보안 취약점 제거
가입 데이터 직접 INSERT 시 유출을 방지하기 위해 Bcrypt를 활용한 단방향 암호화 처리 적용 완료.

-- 3. 테스트 찌꺼기 계정 정리
동 검증 중 생성된 임시 테스트 데이터(ID 4번 이후)의 일괄 소거 작업을 통해 초기 시드 데이터(1~3번)의 외래키(FK) 충돌 방지 및 DB 쾌적성 유지.
---
(💡 이 위키 문서는 DB 스키마 구조가 변경되거나 새로운 기능 테이블이 확장될 때마다 최신화됩니다.)
---