# API 명세서

### API 설계 원본

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?gid=467895615#gid=467895615

## 문서 목적

본 문서는 1팀이 작성한 API 설계 내용을 GitHub Wiki에서 검토받기 위해 정리한 문서입니다.

ERD 설계 전에 API 범위와 요청/응답 흐름을 먼저 확인하기 위한 목적입니다.

## M2 핵심 흐름

회원가입 → 로그인 → 상품 목록 조회 → 상품 상세 조회 → 주문 생성 → 결제 MOCK 처리 → 받은 선물함 조회 → 선물 상세 조회 → 바코드 조회 → 선물 사용 처리

## API 전체 목록

| 분류 | 기능 | Method | URL | 주요 데이터 |
| --- | --- | --- | --- | --- |
| 회원 | 회원가입 | POST | /users/signup | email, password, name, phone, birth_date, gender |
| 회원 | 로그인 | POST | /users/login | email, password |
| 회원 | 로그아웃 | POST | /users/logout | 로그인 세션 |
| 회원 | 내 정보 조회 | GET | /users/me | 현재 로그인 사용자 |
| 상품 | 상품 목록 조회 | GET | /products | productId, name, price, thumbnailUrl, category |
| 상품 | 상품 상세 조회 | GET | /products/{id} | productId, name, price, description, thumbnailUrl |
| 주문 | 주문 생성 | POST | /orders | buyer_id, receiver_id, product_id, giftMessage |
| 주문 | 주문 상세 조회 | GET | /orders/{id} | orderId, buyer, receiver, product, paymentStatus |
| 주문 | 주문 내역 조회 | GET | /users/{id}/orders | orderId, productName, totalPrice, paymentStatus |
| 결제 | 결제 MOCK 처리 | POST | /payments/mock | order_id, amount, payment_method |
| 선물함 | 받은 선물 목록 조회 | GET | /users/{id}/gifts | giftId, productName, senderName, status |
| 선물함 | 미사용 선물함 조회 | GET | /users/{id}/gifts?status=unused | giftId, productName, brandName, imageUrl, status |
| 선물함 | 사용완료 선물함 조회 | GET | /users/{id}/gifts?status=used | giftId, productName, status, usedAt |
| 선물 | 선물 상세 조회 | GET | /gifts/{id} | giftId, product, sender, receiver, message, barcode, status |
| 바코드 | 바코드 조회 | GET | /gifts/{id}/barcode | giftId, barcode, barcodeImageUrl, status |
| 바코드 | 선물 사용 처리 | PATCH | /gifts/{id}/use | giftId, status, usedAt |

## 기능별 설계 내용

### 회원

회원 기능은 회원가입, 로그인, 로그아웃, 내 정보 조회로 구성했습니다.

회원가입은 이메일, 비밀번호, 이름, 전화번호, 생년월일, 성별을 입력받아 사용자 계정을 생성합니다.

로그인은 이메일과 비밀번호를 검증한 뒤 로그인 세션을 생성합니다.

내 정보 조회는 현재 로그인한 사용자의 정보를 화면에서 확인하기 위한 API입니다.

### 상품

상품 기능은 상품 목록 조회와 상품 상세 조회로 구성했습니다.

상품 목록 조회는 홈 화면의 상품 카드 목록을 보여주기 위한 API입니다.

상품 상세 조회는 주문서로 이동하기 전 상품의 가격, 설명, 이미지 등 상세 정보를 확인하기 위한 API입니다.

### 주문

주문 기능은 주문 생성, 주문 상세 조회, 주문 내역 조회로 구성했습니다.

주문 생성은 구매자, 수신자, 상품, 선물 메시지를 바탕으로 주문을 생성합니다.

주문 상세 조회는 주문 완료 화면에서 주문 결과를 확인하기 위한 API입니다.

주문 내역 조회는 현재 M2 필수 흐름에 포함할지 확인이 필요한 상태입니다.

### 결제

결제는 실제 결제 연동 없이 MOCK 방식으로 처리합니다.

결제 MOCK API는 주문을 결제 완료 상태로 변경하고, 이후 선물함에서 조회할 수 있는 선물 데이터를 생성하는 흐름으로 설계했습니다.

### 선물함

선물함 기능은 받은 선물 목록 조회, 미사용 선물함 조회, 사용완료 선물함 조회로 구성했습니다.

현재 설계는 `status` 쿼리 파라미터로 미사용/사용완료 탭을 구분하는 방식입니다.

전체 선물 목록을 조회한 뒤 FE에서 `status`로 나누는 방식도 가능하므로, 해당 부분은 검토가 필요합니다.

### 선물 상세 및 바코드

선물 상세 조회는 상품 정보, 보낸 사람, 받은 사람, 메시지, 바코드, 사용 상태를 확인하기 위한 API입니다.

바코드 조회는 선물 사용 화면에서 필요한 바코드 번호 또는 이미지 정보를 조회합니다.

선물 사용 처리는 선물 상태를 미사용에서 사용완료로 변경합니다.

## 화면별 필요한 API

| 화면 | 필요한 API |
| --- | --- |
| 회원가입 | POST /users/signup |
| 로그인 | POST /users/login |
| 홈 | GET /products |
| 상품 상세 | GET /products/{id} |
| 주문서 | POST /orders |
| 결제 완료 | POST /payments/mock, GET /orders/{id} |
| 선물함 | GET /users/{id}/gifts 또는 GET /users/{id}/gifts?status=unused |
| 선물 사용 | GET /gifts/{id}, GET /gifts/{id}/barcode, PATCH /gifts/{id}/use |

## 주요 응답 데이터 기준

| 기능 | 필요한 응답 데이터 |
| --- | --- |
| 상품 목록 조회 | productId, name, price, thumbnailUrl, category |
| 상품 상세 조회 | productId, name, price, description, thumbnailUrl, category |
| 주문 생성 | orderId, buyerId, receiverId, productId, totalPrice, paymentStatus, giftMessage |
| 주문 상세 조회 | orderId, buyer, receiver, product, paymentStatus, giftId |
| 받은 선물 목록 조회 | giftId, productId, productName, thumbnailUrl 또는 imageUrl, brandName, senderName, status |
| 선물 상세 조회 | giftId, product, sender, receiver, message, barcode, status, usedAt |
| 바코드 조회 | giftId, barcode, barcodeImageUrl, status |
| 선물 사용 처리 | giftId, status, usedAt |

## 검토 예상 부분

- M2 필수 흐름 기준으로 API가 과하거나 부족하지 않은지
- API 요청/응답 필드명이 일관적인지
- 선물함과 선물 상세 화면에 필요한 응답 데이터가 충분한지

## API 상세 요약

### 회원

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 회원가입 | POST /users/signup | userId, email, name, phone, birthDate, gender | 201, 400, 409, 500 |
| 로그인 | POST /users/login | userId, email, name | 200, 400, 401, 500 |
| 로그아웃 | POST /users/logout | logout_success | 200, 401, 500 |
| 내 정보 조회 | GET /users/me | userId, email, name, phone, birthDate, gender | 200, 401, 500 |

### 상품

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 상품 목록 조회 | GET /products | productId, name, price, thumbnailUrl, category | 200, 500 |
| 상품 상세 조회 | GET /products/{id} | productId, name, price, description, thumbnailUrl, category | 200, 400, 404, 500 |

### 주문

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 주문 생성 | POST /orders | orderId, buyerId, receiverId, productId, totalPrice, paymentStatus, giftMessage | 201, 400, 401, 404, 500 |
| 주문 상세 조회 | GET /orders/{id} | orderId, buyer, receiver, product, paymentStatus, giftId | 200, 400, 401, 403, 404, 500 |
| 주문 내역 조회 | GET /users/{id}/orders | orderId, productId, productName, totalPrice, paymentStatus | 200, 400, 401, 403, 404, 500 |

### 결제

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 결제 MOCK 처리 | POST /payments/mock | orderId, amount, paymentMethod, paymentStatus, giftId | 200, 400, 401, 404, 500 |

### 선물함

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 받은 선물 목록 조회 | GET /users/{id}/gifts | giftId, productId, productName, thumbnailUrl, senderName, status | 200, 400, 401, 403, 404, 500 |
| 미사용 선물함 조회 | GET /users/{id}/gifts?status=unused | giftId, productId, productName, brandName, imageUrl, status, barcode | 200, 400, 401, 403, 500 |
| 사용완료 선물함 조회 | GET /users/{id}/gifts?status=used | giftId, productId, productName, status, usedAt | 200, 400, 401, 403, 500 |

### 선물 상세 및 바코드

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 선물 상세 조회 | GET /gifts/{id} | giftId, product, sender, receiver, message, barcode, status, usedAt | 200, 400, 401, 403, 404, 500 |
| 바코드 조회 | GET /gifts/{id}/barcode | giftId, barcode, barcodeImageUrl, status | 200, 400, 401, 403, 404, 500 |
| 선물 사용 처리 | PATCH /gifts/{id}/use | giftId, status, usedAt | 200, 400, 401, 403, 404, 500 |

## 검토 요청

위 API 설계를 기준으로 검토 부탁드립니다.

검토 후 API 범위와 요청/응답 필드를 확정한 뒤, 해당 내용을 기준으로 ERD 설계를 진행할 예정입니다.