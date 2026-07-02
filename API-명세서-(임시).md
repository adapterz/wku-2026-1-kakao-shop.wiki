# API 명세서

## 문서 상태

검토 요청 문서입니다.

본 문서는 2026-07-02 기준 1팀이 작성한 API 설계 내용을 바탕으로, 팀원 및 강사님 검토를 받기 위해 정리한 문서입니다.

상세 요청값, 응답 예시, 상태 코드는 Google Sheet 원본을 기준으로 확인합니다.

## API 설계 원본

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?gid=467895615#gid=467895615

## 검토 목적

- M2 핵심 선물 흐름에 필요한 API 범위가 적절한지 확인합니다.
- API 흐름과 ERD 테이블 구조가 맞는지 검토합니다.
- 주문 생성, 결제 MOCK, 선물 발급, 선물 사용 흐름이 자연스러운지 확인합니다.
- API 응답 필드가 FE 화면 구현과 DB 설계에 충분한지 확인합니다.

## 핵심 흐름

회원가입 → 로그인 → 상품 조회 → 주문 생성 → 결제 MOCK → 선물 발급 → 선물함 조회 → 바코드 조회 → 선물 사용

## 현재 ERD 검토 기준

| 테이블 | 역할 |
| --- | --- |
| users | 회원 정보, 구매자, 수신자 |
| products | 상품 원본 정보 |
| orders | 주문 정보, 결제 상태, 선물 메시지 |
| gifts | 결제 완료 후 발급되는 선물 교환권, 바코드, 사용 상태 |

payments 테이블은 만들지 않는 방향으로 설계했습니다.

결제 상태는 `orders.payment_status`에서 관리하고, `/payments/mock`은 실제 결제 기록 저장이 아니라 주문을 결제 완료 처리하고 선물을 발급하는 MOCK 처리 API로 설계했습니다.

## 테이블 역할 초안

### users

회원가입과 로그인을 위한 사용자 정보를 저장합니다.

주요 컬럼 후보:

- id
- email
- password
- name
- phone
- birth_date
- gender
- created_at
- updated_at
- deleted_at

### products

상품 목록과 상품 상세 화면에 필요한 상품 원본 정보를 저장합니다.

주요 컬럼 후보:

- id
- name
- price
- description
- thumbnail_url
- category
- brand_name
- created_at
- updated_at

### orders

주문 정보와 결제 상태를 저장합니다.

orders가 관리하는 정보:

- 구매자
- 수신자
- 상품
- 선물 메시지
- 총 결제 금액
- 결제 상태
- 결제 수단
- 결제 완료 시각

주요 컬럼 후보:

- id
- buyer_id
- receiver_id
- product_id
- gift_message
- total_price
- payment_status
- payment_method
- paid_at
- created_at
- updated_at

### gifts

결제 완료 후 발급되는 선물 교환권 정보를 저장합니다.

gifts가 관리하는 정보:

- 어떤 주문에서 발급되었는지
- 어떤 상품 교환권인지
- 바코드 정보
- 사용 상태
- 사용 시각
- 만료 시각

주요 컬럼 후보:

- id
- order_id
- product_id
- barcode
- barcode_image_url
- status
- used_at
- expired_at
- created_at
- updated_at

## ERD 관계 검토

| 관계 | 설명 |
| --- | --- |
| users 1 : N orders | 한 사용자는 여러 주문의 구매자가 될 수 있음 |
| users 1 : N orders | 한 사용자는 여러 주문의 수신자가 될 수 있음 |
| products 1 : N orders | 하나의 상품은 여러 주문에 포함될 수 있음 |
| orders 1 : 0..1 gifts | 주문 생성 직후에는 gift가 없고, 결제 완료 후 gift가 생성됨 |
| products 1 : N gifts | 하나의 상품은 여러 선물 교환권으로 발급될 수 있음 |

## 핵심 설계 의도

### 1. payments 테이블을 만들지 않는 이유

이번 프로젝트는 실제 PG 결제를 구현하지 않습니다.

따라서 별도의 `payments` 테이블을 만들기보다, 결제 상태를 `orders` 테이블에서 관리하는 방향으로 설계했습니다.

`/payments/mock` API 처리 시 예상 흐름:

- `orders.payment_status`를 `paid`로 변경
- `orders.payment_method`를 `mock`으로 저장
- `orders.paid_at` 저장
- `gifts` row 생성
- `gifts.status`를 `unused`로 저장
- 바코드 및 만료일 생성

### 2. orders와 gifts를 분리한 이유

`orders`는 주문과 결제 상태를 담당합니다.

`gifts`는 결제 완료 후 발급되는 실제 선물 교환권을 담당합니다.

| 구분 | 역할 |
| --- | --- |
| orders | 주문 정보, 결제 상태, 선물 메시지 |
| gifts | 발급된 교환권, 바코드, 사용 상태, 만료일 |

즉, `orders`는 주문/결제 흐름을 관리하고 `gifts`는 선물 사용 흐름을 관리합니다.

### 3. gifts에 product_id를 포함한 이유

정규화 관점에서는 `gifts.order_id → orders.product_id`로 상품을 찾을 수 있습니다.

하지만 `gifts`를 실제 선물 교환권 테이블로 본다면, 선물 ID만으로 어떤 상품 교환권인지 알 수 있도록 `gifts.product_id`를 포함하는 방향으로 설계했습니다.

일반적으로 `gifts.product_id`는 결제 성공 시 `orders.product_id`를 복사해서 저장합니다.

## API 기능 목록

| 분류 | API | 역할 |
| --- | --- | --- |
| 회원 | POST /users/signup | 회원가입 |
| 회원 | POST /users/login | 로그인 |
| 회원 | POST /users/logout | 로그아웃 |
| 회원 | GET /users/me | 내 정보 조회 |
| 상품 | GET /products | 상품 목록 조회 |
| 상품 | GET /products/{id} | 상품 상세 조회 |
| 주문 | POST /orders | 주문 생성 및 선물 메시지 저장 |
| 주문 | GET /orders/{id} | 주문 상세 조회 |
| 주문 | GET /users/{id}/orders | 사용자 주문 내역 조회 |
| 결제 | POST /payments/mock | MOCK 결제 처리 및 선물 발급 |
| 선물 | GET /users/{id}/gifts | 받은 선물함 조회 |
| 선물 | GET /users/{id}/gifts?status=unused | 미사용 선물 조회 |
| 선물 | GET /users/{id}/gifts?status=used | 사용완료 선물 조회 |
| 선물 | GET /gifts/{id} | 선물 상세 조회 |
| 선물 | GET /gifts/{id}/barcode | 바코드 조회 |
| 선물 | PATCH /gifts/{id}/use | 선물 사용 처리 |

## API별 DB 처리 흐름

| API | 주요 DB 처리 |
| --- | --- |
| POST /users/signup | users row 생성 |
| POST /users/login | users.email 조회, password 검증, 세션 생성 |
| GET /products | products 목록 조회 |
| GET /products/{id} | products.id 기준 상세 조회 |
| POST /orders | products 가격 조회 후 orders row 생성, payment_status는 pending |
| POST /payments/mock | orders 결제 완료 처리 후 gifts row 생성 |
| GET /users/{id}/gifts | 수신자 기준 gifts, orders, products, users 조인 |
| GET /gifts/{id} | gifts 기준 상품, 보낸 사람, 받는 사람, 메시지 조회 |
| GET /gifts/{id}/barcode | gifts.barcode, barcode_image_url, status 조회 |
| PATCH /gifts/{id}/use | gifts.status를 used로 변경, used_at 저장 |

## 전체 API 작동 흐름

1. 사용자가 회원가입합니다.
2. 사용자가 로그인합니다.
3. 상품 목록을 조회합니다.
4. 상품 상세를 조회합니다.
5. 받을 사람, 상품, 선물 메시지를 입력해서 주문을 생성합니다.
6. 주문 생성 직후 `orders.payment_status`는 `pending`입니다.
7. 아직 결제 전이므로 `gifts`는 발급되지 않은 상태입니다.
8. `/payments/mock` API를 호출해서 결제 성공을 모의 처리합니다.
9. 결제 성공 시 `orders.payment_status`가 `paid`로 변경됩니다.
10. 결제 성공 시 `gifts` 테이블에 선물 교환권이 생성됩니다.
11. 받은 사람은 선물함에서 선물을 조회합니다.
12. 선물 상세와 바코드를 조회합니다.
13. 선물을 사용하면 `gifts.status`가 `used`로 변경되고 `used_at`이 저장됩니다.

## 선물 상세 응답 필드와 DB 위치

| API 응답 필드 | DB 위치 |
| --- | --- |
| giftId | gifts.id |
| product.productId | gifts.product_id 또는 products.id |
| product.name | products.name |
| product.thumbnailUrl | products.thumbnail_url |
| product.brandName | products.brand_name |
| sender.userId | orders.buyer_id |
| sender.name | users.name |
| receiver.userId | orders.receiver_id |
| receiver.name | users.name |
| message | orders.gift_message |
| barcode | gifts.barcode |
| barcodeImageUrl | gifts.barcode_image_url |
| status | gifts.status |
| usedAt | gifts.used_at |
| expiredAt | gifts.expired_at |
| createdAt | gifts.created_at |

## 검토 요청 사항

### 필수 흐름 검토

- [ ] 회원가입 → 로그인 → 상품 조회 → 주문 생성 → 결제 MOCK → 선물 발급 → 선물함 조회 → 선물 사용 흐름이 끊기지 않는가?
- [ ] orders와 gifts의 역할 분리가 명확한가?
- [ ] payments 테이블 없이 orders에서 결제 상태를 관리하는 방식이 적절한가?
- [ ] `/orders`는 주문 생성만 담당하고, 실제 선물 발급은 `/payments/mock`에서 처리하는 흐름이 적절한가?
- [ ] giftMessage 저장 위치를 `orders.gift_message`로 두는 것이 적절한가?
- [ ] gifts에 product_id를 포함하는 구조가 팀 기준에서 이해하기 쉬운가?
- [ ] orders 1 : 0..1 gifts 관계가 API 흐름과 맞는가?
- [ ] 선물 사용 시 gifts.status가 `unused` → `used`로 변경되는 흐름이 명확한가?
- [ ] 만료된 선물 처리 기준이 필요한가?
- [ ] 이미 결제된 주문에 대한 재결제 방지 처리가 필요한가?

### 필드명 통일 검토

- [ ] `giftMessage`와 `gift_message` 매핑이 명확한가?
- [ ] `thumbnailUrl`과 `imageUrl` 중 어떤 필드명을 사용할지 통일했는가?
- [ ] `brandName`을 상품 목록/상세/선물함 응답에 일관되게 포함할 것인가?
- [ ] `userId`, `productId`, `orderId`, `giftId` 응답 필드명을 통일했는가?

### 인증/권한 검토

- [ ] buyer_id를 request body로 받을지, 로그인 사용자 정보에서 가져올지 결정했는가?
- [ ] 내 주문 내역은 본인만 조회 가능한가?
- [ ] 받은 선물함은 수신자 본인만 조회 가능한가?
- [ ] 선물 상세와 바코드는 관련 사용자만 조회 가능한가?
- [ ] 선물 사용 처리는 수신자만 가능한가?

## 최종 검토 문장

이번 API 설계의 핵심은 주문과 선물을 분리해서, `orders`는 주문 및 결제 상태를 관리하고, `gifts`는 결제 완료 후 발급되는 선불 교환권의 바코드, 사용 상태, 만료일을 관리하는 구조입니다.