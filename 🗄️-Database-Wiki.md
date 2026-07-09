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
| 회원 | 회원가입/로그인 | `users` | `id`, `email`, `password`, `name`, `phone` | **필수** |
| 상품 | 상품 목록/상세 조회 | `products` | `id`, `name`, `price`, `thumbnail_url` | **필수** |
| 주문 | 주문 생성/결제 MOCK | `orders` | `id`, `user_id`, `product_id`, `total_price` | **필수** |
| 선물 | 받은 선물함/바코드 사용 | `gifts` | `id`, `order_id`, `status`, `barcode` | **필수** |

---

## 3. 테이블별 상세 필드 명세

### ① `users` (회원 테이블)
> **설명:** 서비스 사용자 계정 정보 및 암호화된 인증 데이터를 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | 유저 고유 식별 번호 |
| `email` | VARCHAR(100) | **UNIQUE**, NOT NULL | 로그인용 이메일 계정 (중복 불가) |
| `password` | VARCHAR(255) | NOT NULL | **Bcrypt 암호화 해시값** 형태로 저장 |
| `name` | VARCHAR(50) | NOT NULL | 사용자 실명 |
| `phone` | VARCHAR(20) | NOT NULL | 하이픈(-) 포함 연락처 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 계정 생성 일시 |

### ② `products` (상품 테이블)
> **설명:** 익산 환승패스 테마 기반의 판매 상품 자원 18개를 적재하고 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | 상품 고유 식별 번호 |
| `name` | VARCHAR(100) | NOT NULL | 패스 상품명 (예: 익산역 도착, 시내 이동 등) |
| `price` | INT | NOT NULL | 상품 판매 가격 |
| `thumbnail_url` | VARCHAR(255) | DEFAULT NULL | 상품 메인 이미지 주소 |
| `category` | VARCHAR(50) | NOT NULL | 추천 패스, 시내버스, 관광 코스 등 분류 |

### ③ `orders` (주문 테이블)
> **설명:** 사용자가 상품을 구매한 이력 및 결제 상태를 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | 주문 고유 식별 번호 |
| `user_id` | INT | **FOREIGN KEY (users.id)** | 주문을 진행한 회원 고유 번호 |
| `product_id` | INT | **FOREIGN KEY (products.id)** | 구매한 상품 고유 번호 |
| `total_price` | INT | NOT NULL | 최종 결제 금액 |
| `gift_message` | TEXT | DEFAULT NULL | 선물하기 시 작성한 카드 메시지 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 주문 및 결제 완료 일시 |

### ④ `gifts` (선물 테이블)
> **설명:** 주문과 1:1 매핑되어 발급되는 선물 바코드 및 사용 상태를 관리합니다.

| 필드명 | 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | 선물함 고유 식별 번호 |
| `order_id` | INT | **FOREIGN KEY (orders.id), UNIQUE** | 연결된 주문 고유 번호 (1:1 연동) |
| `status` | VARCHAR(20) | DEFAULT 'UNUSED' | 선물 상태 (**UNUSED** / **USED** / EXPIRED) |
| `barcode` | VARCHAR(50) | UNIQUE, NOT NULL | 화면 시연용 고유 바코드 번호 |
| `used_at` | TIMESTAMP | DEFAULT NULL | 바코드 실사용 및 상태 변경 일시 |

---

## 4. 인프라 구축 및 세팅 가이드
> **[요약] 외래키 참조 의존성 충돌 방지를 위한 빌드 순서 정의**

새로운 인프라 환경(로컬 또는 AWS EC2)에 데이터베이스를 배포하거나 초기화할 때는 테이블 간 의존성으로 인해 반드시 아래 순서대로 스크립트를 빌드해야 합니다.

```sql
-- 1. 가상 가상 환경 내 MySQL 접속 및 베이스 디렉토리 생성
CREATE DATABASE kakao_gift;
USE kakao_gift;

-- 2. 스키마 로드 (테이블 및 FK 제약조건 우선 생성)
source db/schema.sql;

-- 3. 데이터 적재 (테스트 유저 및 익산 환승패스 초기 상품 18개 주입)
source db/seed.sql;


