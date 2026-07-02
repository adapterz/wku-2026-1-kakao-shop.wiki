# API 명세서

## API 설계 원본

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?gid=467895615#gid=467895615

## 문서 목적

본 문서는 1팀이 작성한 API 설계 내용을 GitHub Wiki에서 검토받기 위해 정리한 문서입니다.

ERD 설계 전에 API 범위와 요청/응답 흐름을 먼저 확인하기 위한 목적입니다.

## M2 핵심 흐름

회원가입 → 로그인 → 상품 목록 조회 → 상품 상세 조회 → 주문 생성 → 결제 MOCK 처리 → 받은 선물함 조회 → 선물 상세 조회 → 바코드 조회 → 선물 사용 처리

## API 목록

| 분류 | 기능 | Method | URL | 역할 |
| --- | --- | --- | --- | --- |
| 회원 | 회원가입 | POST | /users/signup | 사용자 계정 생성 |
| 회원 | 로그인 | POST | /users/login | 로그인 세션 생성 |
| 회원 | 로그아웃 | POST | /users/logout | 로그인 세션 만료 |
| 회원 | 내 정보 조회 | GET | /users/me | 현재 로그인 사용자 정보 조회 |
| 상품 | 상품 목록 조회 | GET | /products | 홈 상품 목록 조회 |
| 상품 | 상품 상세 조회 | GET | /products/{id} | 상품 상세 화면 조회 |
| 주문 | 주문 생성 | POST | /orders | 상품, 수신자, 메시지를 바탕으로 주문 생성 |
| 주문 | 주문 상세 조회 | GET | /orders/{id} | 주문 완료 화면 확인용 |
| 주문 | 주문 내역 조회 | GET | /users/{id}/orders | 사용자 주문 내역 조회 |
| 결제 | 결제 MOCK 처리 | POST | /payments/mock | 실제 결제 없이 결제 성공 처리 |
| 선물함 | 받은 선물 목록 조회 | GET | /users/{id}/gifts | 받은 선물 전체 조회 |
| 선물함 | 미사용 선물함 조회 | GET | /users/{id}/gifts?status=unused | 미사용 선물 조회 |
| 선물함 | 사용완료 선물함 조회 | GET | /users/{id}/gifts?status=used | 사용완료 선물 조회 |
| 선물 | 선물 상세 조회 | GET | /gifts/{id} | 선물 상세 정보 조회 |
| 바코드 | 바코드 조회 | GET | /gifts/{id}/barcode | 바코드 번호/이미지 조회 |
| 바코드 | 선물 사용 처리 | PATCH | /gifts/{id}/use | 선물 상태를 사용 완료로 변경 |

## 주요 API 흐름

### 회원

회원 관련 API는 회원가입, 로그인, 로그아웃, 내 정보 조회로 구성했습니다.

- 회원가입: 사용자 정보를 입력받아 계정을 생성합니다.
- 로그인: 이메일과 비밀번호를 검증하고 로그인 세션을 생성합니다.
- 로그아웃: 로그인 세션을 만료합니다.
- 내 정보 조회: 현재 로그인한 사용자의 정보를 조회합니다.

### 상품

상품 관련 API는 상품 목록 조회와 상품 상세 조회로 구성했습니다.

- 상품 목록 조회: 홈 화면에 표시할 상품 목록을 조회합니다.
- 상품 상세 조회: 특정 상품의 상세 정보를 조회합니다.

### 주문

주문 관련 API는 주문 생성, 주문 상세 조회, 주문 내역 조회로 구성했습니다.

- 주문 생성: 구매자, 수신자, 상품, 선물 메시지를 바탕으로 주문을 생성합니다.
- 주문 상세 조회: 주문 완료 화면에서 필요한 주문 정보를 조회합니다.
- 주문 내역 조회: 사용자가 주문한 내역을 조회합니다.

주문 내역 조회는 M2 필수 흐름에 포함할지 여부를 확인한 뒤 유지 여부를 결정할 예정입니다.

### 결제

결제는 실제 PG 연동 없이 MOCK 방식으로 처리합니다.

- 결제 MOCK 처리: 주문을 결제 완료 상태로 변경하고, 이후 선물함에서 확인할 수 있는 선물 데이터를 생성하는 흐름으로 설계했습니다.

### 선물함

선물함 관련 API는 받은 선물 목록 조회, 미사용 선물 조회, 사용완료 선물 조회로 구성했습니다.

- 받은 선물 목록 조회: 사용자가 받은 전체 선물 목록을 조회합니다.
- 미사용 선물 조회: 아직 사용하지 않은 선물만 조회합니다.
- 사용완료 선물 조회: 이미 사용한 선물만 조회합니다.

미사용/사용완료 탭은 쿼리 파라미터로 구분하는 방식으로 설계했습니다.

### 선물 상세 및 바코드

선물 상세와 바코드 관련 API는 선물 상세 조회, 바코드 조회, 선물 사용 처리로 구성했습니다.

- 선물 상세 조회: 상품 정보, 보낸 사람, 받은 사람, 메시지, 사용 상태 등을 조회합니다.
- 바코드 조회: 선물 사용에 필요한 바코드 정보를 조회합니다.
- 선물 사용 처리: 선물 상태를 미사용에서 사용완료로 변경합니다.

## API 상세

### 1. 회원가입

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | /users/signup | email, password, name, phone, birth_date, gender | 이메일, 비밀번호, 이름, 전화번호, 생년월일, 성별을 입력받아 새로운 사용자 계정을 생성 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 201 | { "status": 201, "message": "register_success", "data": { "userId": 1, "email": "test@test.kr", "name": "홍길동", "phone": "010-1234-5678", "birthDate": "2000-01-01", "gender": "M" } } |
| 400 | { "status": 400, "message": "required_email", "data": null } |
| 400 | { "status": 400, "message": "required_password", "data": null } |
| 400 | { "status": 400, "message": "invalid_email", "data": null } |
| 409 | { "status": 409, "message": "already_exist_email", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 2. 로그인

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | /users/login | email, password | 이메일과 비밀번호를 검증하여 로그인 세션 생성 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "login_success", "data": { "userId": 1, "email": "test@test.kr", "name": "홍길동" } } |
| 400 | { "status": 400, "message": "required_email", "data": null } |
| 400 | { "status": 400, "message": "required_password", "data": null } |
| 401 | { "status": 401, "message": "invalid_email_or_password", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 3. 상품 목록 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /products | 없음 | 등록된 모든 상품 목록 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_products_success", "data": [ { "productId": 1, "name": "아메리카노", "price": 4500, "thumbnailUrl": "/public/image/product/americano.jpg", "category": "coffee" } ] } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 4. 상품 상세 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /products/{id} | 없음 | 특정 상품 ID에 해당하는 상품 상세 정보 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_product_success", "data": { "productId": 1, "name": "아메리카노", "price": 4500, "description": "진한 에스프레소 커피", "thumbnailUrl": "/public/image/product/americano.jpg", "category": "coffee" } } |
| 400 | { "status": 400, "message": "invalid_product_id", "data": null } |
| 404 | { "status": 404, "message": "not_found_product", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 5. 주문 생성

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | /orders | buyer_id, receiver_id, product_id, giftMessage | 구매자, 수신자, 상품, 선물 메시지를 바탕으로 주문 생성 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 201 | { "status": 201, "message": "create_order_success", "data": { "orderId": 1, "buyerId": 1, "receiverId": 1, "productId": 1, "totalPrice": 4500, "paymentStatus": "pending", "giftMessage": "생일 축하해!" } } |
| 400 | { "status": 400, "message": "required_buyer_id", "data": null } |
| 400 | { "status": 400, "message": "required_receiver_id", "data": null } |
| 400 | { "status": 400, "message": "required_product_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 404 | { "status": 404, "message": "not_found_product", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 6. 주문 상세 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /orders/{id} | 없음 | 특정 주문 ID에 대한 주문 상세 정보 및 결제 상태 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_order_success", "data": { "orderId": 1, "buyer": { "userId": 1, "name": "홍길동" }, "receiver": { "userId": 1, "name": "홍길동" }, "product": { "productId": 1, "name": "아메리카노", "price": 4500 }, "paymentStatus": "paid", "giftId": 1 } } |
| 400 | { "status": 400, "message": "invalid_order_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_order", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 7. 주문 내역 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /users/{id}/orders | 없음 | 특정 사용자가 주문한 내역 목록 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_user_orders_success", "data": [ { "orderId": 1, "productId": 1, "productName": "아메리카노", "totalPrice": 4500, "paymentStatus": "paid" } ] } |
| 400 | { "status": 400, "message": "invalid_user_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_user", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 8. 받은 선물 목록 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /users/{id}/gifts | 없음 | 특정 사용자가 받은 전체 선물 목록 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_user_gifts_success", "data": [ { "giftId": 1, "productId": 1, "productName": "아메리카노", "thumbnailUrl": "/public/image/product/americano.jpg", "senderName": "홍길동", "status": "unused" } ] } |
| 400 | { "status": 400, "message": "invalid_user_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_user", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 9. 미사용 선물함 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /users/{id}/gifts?status=unused | 없음 | 받은 선물 중 아직 사용하지 않은 선물 목록 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_user_gifts_success", "data": [ { "giftId": 1, "productId": 1, "productName": "아메리카노", "brandName": "메가MGC커피", "imageUrl": "https://example.com/images/products/americano.png", "status": "unused", "barcode": "8800000000001" } ] } |
| 400 | { "status": 400, "message": "invalid_user_id", "data": null } |
| 400 | { "status": 400, "message": "invalid_status", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 10. 사용완료 선물함 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /users/{id}/gifts?status=used | 없음 | 받은 선물 중 이미 사용 완료된 선물 목록 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_user_gifts_success", "data": [ { "giftId": 2, "productId": 1, "productName": "아메리카노", "status": "used", "usedAt": "2026-07-01T09:00:00.000Z" } ] } |
| 400 | { "status": 400, "message": "invalid_user_id", "data": null } |
| 400 | { "status": 400, "message": "invalid_status", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 11. 선물 상세 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /gifts/{id} | 없음 | 받은 선물의 상품, 보낸 사람, 받은 사람, 메시지, 바코드, 상태 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_gift_success", "data": { "giftId": 1, "product": { "productId": 1, "name": "아메리카노", "thumbnailUrl": "/public/image/product/americano.jpg" }, "sender": { "userId": 1, "name": "홍길동" }, "receiver": { "userId": 1, "name": "홍길동" }, "message": "고마워!", "barcode": "8800000000001", "status": "unused", "usedAt": null } } |
| 400 | { "status": 400, "message": "invalid_gift_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_gift", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 12. 결제 MOCK 처리

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | /payments/mock | order_id, amount, payment_method | 실제 결제 연동 없이 테스트용 결제 성공 처리 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "mock_payment_success", "data": { "orderId": 1, "amount": 4500, "paymentMethod": "mock", "paymentStatus": "paid", "giftId": 1, "status": "unused" } } |
| 400 | { "status": 400, "message": "required_order_id", "data": null } |
| 400 | { "status": 400, "message": "invalid_amount", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 404 | { "status": 404, "message": "not_found_order", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 13. 바코드 조회

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | /gifts/{id}/barcode | 없음 | 특정 선물 사용에 필요한 바코드 번호 또는 이미지 조회 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "get_barcode_success", "data": { "giftId": 1, "barcode": "8800000000001", "barcodeImageUrl": "/public/image/barcode/1.png", "status": "unused" } } |
| 400 | { "status": 400, "message": "invalid_gift_id", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_gift", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

### 14. 선물 사용 처리

#### 요청 정보

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| PATCH | /gifts/{id}/use | status | 특정 선물 상태를 사용 완료로 변경 |

#### 응답 예시

| status code | 내용 |
| --- | --- |
| 200 | { "status": 200, "message": "use_gift_success", "data": { "giftId": 1, "status": "used", "usedAt": "2026-07-01T09:00:00.000Z" } } |
| 400 | { "status": 400, "message": "invalid_gift_id", "data": null } |
| 400 | { "status": 400, "message": "already_used_gift", "data": null } |
| 401 | { "status": 401, "message": "required_authorization", "data": null } |
| 403 | { "status": 403, "message": "required_permission", "data": null } |
| 404 | { "status": 404, "message": "not_found_gift", "data": null } |
| 500 | { "status": 500, "message": "internal_server_error", "data": null } |

## 주요 응답 데이터 기준

### 상품 목록 조회

- productId
- name
- price
- thumbnailUrl
- category

### 상품 상세 조회

- productId
- name
- price
- description
- thumbnailUrl
- category

### 주문 생성

요청 데이터:

- buyer_id
- receiver_id
- product_id
- giftMessage

응답 데이터:

- orderId
- buyerId
- receiverId
- productId
- totalPrice
- paymentStatus
- giftMessage
- createdAt

### 받은 선물 목록 조회

- giftId
- productId
- productName
- thumbnailUrl 또는 imageUrl
- brandName
- senderName
- status
- createdAt

### 선물 상세 조회

- giftId
- product
- sender
- receiver
- message
- barcode
- status
- usedAt
- createdAt

### 바코드 조회

- giftId
- barcode
- barcodeImageUrl
- status

### 선물 사용 처리

- giftId
- status
- usedAt

## 검토 예상 부분

- M2 필수 흐름 기준으로 API가 과하거나 부족하지 않은지
- 미사용/사용완료 선물함을 쿼리 파라미터로 나누는 방식이 적절한지
- API 요청/응답 필드명이 일관적인지
- 선물함과 선물 상세 화면에 필요한 응답 데이터가 충분한지
- 주문 내역 조회가 M2 필수 범위인지, M3 이후 기능인지

## 검토 요청

위 API 설계를 기준으로 검토 부탁드립니다.

검토 후 API 범위와 요청/응답 필드를 확정한 뒤, 해당 내용을 기준으로 ERD 설계를 진행할 예정입니다.