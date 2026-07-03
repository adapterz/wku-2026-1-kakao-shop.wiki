# ERD 설계

## 문서 상태

작성 예정

## 작성 기준

ERD는 API 설계서를 기준으로 팀 전체가 함께 검토한 뒤 작성합니다.

API에서 필요한 요청 데이터, 응답 데이터, 저장해야 할 데이터를 먼저 확인한 뒤 테이블과 컬럼을 확정합니다.

## 현재 확인할 내용

- 핵심 결론: 서비스 핵심 로직(회원가입 $\rightarrow$ 상품조회 $\rightarrow$ 결제/선물 $\rightarrow$ 바코드 사용)을 완벽히 소화하기 위해 users, products, orders, gifts 4개 테이블 구조가 최종 적합한 것으로 확정합니다.

1. API별 필요한 데이터 확인
결론: API 요청/응답 속성을 분석하여 4개 도메인별 필수 저장 속성을 100% 도출했습니다.

상세 내용:

회원(users): 가입/로그인 및 내 정보 조회를 위한 계정 정보(email, password, name, phone 등) 필요.

상품(products): 목록 및 상세 조회를 위한 카탈로그 정보(name, price, brand_name, thumbnail_url 등) 필요.

주문(orders): 주문 생성 및 내역 조회를 위한 거래 내역(buyer_id, receiver_id, total_price, payment_status 등) 필요.

선물(gifts): 바코드 조회 및 사용 처리를 위한 교환권 정보(barcode, status, expired_at, used_at 등) 필요.

2. users, products, orders, gifts 테이블 필요 여부 검토
결론: 4개 엔티티는 데이터의 생명주기(Lifecycle)와 변경 시점이 각기 다르므로 정규화(3NF) 관점에서 4개 테이블로 분리하는 것이 필수적입니다.

상세 내용:

상품 정보가 바뀌어도 기존 주문 내역이나 발급된 기프티콘 정보는 독립적으로 유지되어야 데이터 무결성이 보장됩니다.

3. orders와 gifts 역할 구분
결론: orders는 '결제 행위(Transaction)'를, gifts는 '발급된 자산(Asset)'을 관리하도록 역할을 엄격히 분리합니다.

상세 내용:

orders 테이블: 누가, 무엇을, 얼마에 사서 누구에게 보냈는가? (결제 완료 시 역할 종료)

gifts 테이블: 발급된 바코드는 무엇이며, 현재 매장에서 사용 가능한 상태인가? (지속적인 상태 모니터링)

4. 선물 사용 상태를 어떤 테이블에서 관리할지 검토
결론: 선물 사용 상태(unused / used)와 사용 일시(used_at)는 gifts 테이블에서 전담 관리합니다.

상세 내용:

orders 테이블은 결제 상태(payment_status: paid)만 관리하며, 오프라인 매장에서 바코드를 스캔하여 사용하는 교환 로직은 gifts 테이블의 상태값을 변경(PATCH /api/gifts/{id}/use)하여 처리합니다.

5. M2 필수 흐름에 필요한 최소 테이블 범위 확정
결론: 장바구니, 포인트, PG 연동 로그 등 부가 기능 테이블은 제외하고, 요구사항을 만족하는 최소·최적의 4개 테이블로 범위를 최종 확정합니다.




## 작성 예정 산출물

- 핵심 테이블 목록

users (사용자): 회원 계정, 인증 정보 및 프로필 관리.

products (상품): 판매/선물 대상 기프티콘 상품 상세 정보 관리.

orders (주문): 상품 구매 및 선물하기 결제 트랜잭션 내역 관리.

gifts (선물/교환권): 수신자에게 발급된 개별 모바일 교환권 및 바코드 소진 상태 관리.


-- 테이블별 주요 컬럼
① users (사용자 테이블)
내용 채워주세요 by Michael
② products (상품 테이블)
내용 채워주세요 by Michael
③ orders (주문 테이블)
내용 채워주세요 by Michael
④ gifts (선물/기프티콘 테이블)
내용 채워주세요 by Michael

- 테이블별 주요 컬럼
① users (사용자 테이블)
내용 채워주세요 by Michael
② products (상품 테이블)
내용 채워주세요 by Michael
③ orders (주문 테이블)
내용 채워주세요 by Michael
④ gifts (선물/기프티콘 테이블)
내용 채워주세요 by Michael




- 테이블 간 관계
users ↔ orders (1:N): 유저 1명은 여러 번 구매(buyer_id)하거나 선물 받을(receiver_id) 수 있습니다.

products ↔ orders / gifts (1:N): 상품 1종류는 여러 주문 및 여러 교환권으로 생성됩니다.

orders ↔ gifts (1:1): 결제 완료된 주문 1건당 정확히 1개의 기프티콘만 발급되어 1:1로 연결됩니다.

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




- schema.sql 반영 기준

**데이터베이스 엔진 및 문자셋:**

MySQL / MariaDB 8.0+ 기준 적용.

선물 축하 메시지의 다국어 및 이모지 완벽 지원을 위해 모든 테이블은 ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci로 생성합니다.

제약 조건 및 무결성 (Foreign Key):

부모 데이터 삭제 시 참조 무결성 오류를 방지하고 트랜잭션 안전성을 높이기 위해 외래키 옵션은 ON DELETE RESTRICT를 적용합니다.

인덱스(Index) 설계 기준:

고유 식별 검색 속도 향상: users(email), gifts(barcode), gifts(order_id)에 UNIQUE INDEX 적용.

목록 조회 API 성능 최적화: 미사용/사용 완료 선물함 필터링 API(GET /api/users/{id}/gifts?status=unused) 대응을 위해 gifts 테이블에 복합 인덱스 idx_receiver_status (receiver_id, status) 설정을 반영합니다.