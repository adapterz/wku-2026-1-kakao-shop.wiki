# API 명세서

## API 설계 원본

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?gid=467895615#gid=467895615

## 문서 목적

본 문서는 Wayne 피드백을 반영하여 수정한 1팀 API 명세서 v2입니다.

ERD 설계 전에 API 범위, 요청/응답 흐름, 필드명을 확정하기 위한 목적입니다.

## v2 주요 변경 사항

Wayne 피드백을 반영하여 API 엔드포인트, 요청/응답 필드 규칙, 중복 API를 정리했습니다.

### 1. 전체 API 공통 규칙 적용

- 모든 API 엔드포인트 앞에 `/api` 접두사를 적용했습니다.
  - 예: `GET /api/products`
- JSON 요청/응답 필드명은 camelCase로 통일했습니다.
  - 예: `buyerId`, `receiverId`, `thumbnailUrl`

- 모든 API 응답은 `status / message / data` 형식을 기본으로 사용합니다.
  - 성공 응답과 실패 응답 모두 동일한 응답 구조를 유지합니다.
  - 성공 응답은 `sendSuccess`, 실패 응답은 `sendError` 공통 함수를 사용합니다.

### 2. 중복/불필요 API 삭제 및 통합

- 결제 MOCK API `POST /api/payments/mock`을 삭제했습니다.
  - 결제는 M2 구현 범위에 포함하지 않습니다.
  - 주문 생성 API `POST /api/orders`에서 주문 생성, 결제 완료 상태 저장, 선물 발급을 함께 처리합니다.

- 바코드 전용 조회 API `GET /api/gifts/{id}/barcode`를 삭제했습니다.
  - 선물 상세 조회 API `GET /api/gifts/{id}` 응답에 바코드 번호와 이미지 URL을 포함합니다.
  - 프론트엔드는 선물 상세 조회 한 번으로 사용 화면에 필요한 데이터를 받을 수 있습니다.

### 3. Optional 기능 분류

- 주문 내역 조회 API `GET /api/users/{id}/orders`는 Optional로 분류했습니다.
  - 주문 내역 화면은 M2 필수 화면이 아니므로 핵심 플로우 완성 후 시간이 남을 경우 구현합니다.

### 4. 선물 수신자 지정 방식 결정

- 선물 수신자 지정 방식은 방법 A, `나에게 선물하기`로 단순화했습니다.
- 별도의 전화번호 유저 검색 API `GET /api/users?phone=`는 구현하지 않습니다.
- 주문 생성 API `POST /api/orders` 요청 body에서는 `buyerId`, `receiverId`를 받지 않습니다.
- 프론트엔드는 `productId`, `giftMessage`만 전송합니다.
- 백엔드는 로그인 세션의 사용자 ID를 기준으로 `buyerId`와 `receiverId`를 동일하게 저장합니다.

## M2 핵심 흐름

 (회원가입 → 로그인 → 상품 목록 조회 → 상품 상세 조회 → 주문 생성 → 받은 선물함 조회 → 선물 상세 조회 → 선물 사용 처리)

## API 전체 목록

| 분류 | 기능 | Method | URL | 주요 데이터 | M2 여부 |
| --- | --- | --- | --- | --- | --- |
| 회원 | 회원가입 | POST | `/api/users/signup` | email, password, name, phone, birthDate, gender | 필수 |
| 회원 | 로그인 | POST | `/api/users/login` | email, password | 필수 |
| 회원 | 로그아웃 | POST | `/api/users/logout` | 로그인 세션 | 보조 |
| 회원 | 내 정보 조회 | GET | `/api/users/me` | 현재 로그인 사용자 | 보조 |
| 상품 | 상품 목록 조회 | GET | `/api/products` | productId, name, price, thumbnailUrl, category | 필수 |
| 상품 | 상품 상세 조회 | GET | `/api/products/{id}` | productId, name, price, description, thumbnailUrl, category | 필수 |
| 주문 | 주문 생성/선물 발급 | POST | `/api/orders` | productId, giftMessage | 필수 |
| 주문 | 주문 상세 조회 | GET | `/api/orders/{id}` | orderId, buyer, receiver, product, paymentStatus, giftId | 필수 |
| 주문 | 주문 내역 조회 | GET | `/api/users/{id}/orders` | orderId, productName, totalPrice, paymentStatus | Optional |
| 선물함 | 받은 선물 목록 조회 | GET | `/api/users/{id}/gifts` | giftId, productName, senderName, status | 필수 |
| 선물함 | 미사용 선물함 조회 | GET | `/api/users/{id}/gifts?status=unused` | giftId, productName, brandName, thumbnailUrl, status | 필수 |
| 선물함 | 사용완료 선물함 조회 | GET | `/api/users/{id}/gifts?status=used` | giftId, productName, status, usedAt | 필수 |
| 선물 | 선물 상세 조회 | GET | `/api/gifts/{id}` | giftId, product, message, barcode, barcodeImageUrl, status | 필수 |
| 선물 | 선물 사용 처리 | PATCH | `/api/gifts/{id}/use` | giftId, status, usedAt | 필수 |

## 기능별 설계 내용

### 회원

회원 기능은 회원가입, 로그인, 로그아웃, 내 정보 조회로 구성했습니다.

회원가입은 이메일, 비밀번호, 이름, 전화번호, 생년월일, 성별을 입력받아 사용자 계정을 생성합니다.

로그인은 이메일과 비밀번호를 검증한 뒤 로그인 세션을 생성합니다.

로그아웃은 현재 로그인 세션을 만료합니다.

내 정보 조회는 현재 로그인한 사용자의 정보를 화면에서 확인하기 위한 API입니다.

### 상품

상품 기능은 상품 목록 조회와 상품 상세 조회로 구성했습니다.

상품 목록 조회는 홈 화면의 상품 카드 목록을 보여주기 위한 API입니다.

상품 상세 조회는 주문서로 이동하기 전 상품의 가격, 설명, 이미지 등 상세 정보를 확인하기 위한 API입니다.

익산 환승패스 테마 적용 시 상품 데이터는 버스 1일권, 환승패스, 승차권 묶음 등으로 치환합니다.

### 주문

주문 기능은 주문 생성/선물 발급, 주문 상세 조회, 주문 내역 조회로 구성했습니다.

주문 생성/선물 발급 API는 로그인한 사용자가 선택한 상품을 본인에게 선물하는 주문을 생성하고, 동시에 선물 데이터를 발급합니다.

주문 생성 요청 body에는 `productId`, `giftMessage`만 포함합니다.

`buyerId`와 `receiverId`는 요청 body로 받지 않고, 로그인 세션의 사용자 ID를 기준으로 서버에서 동일하게 처리합니다.

주문 생성 시 `paymentStatus`는 결제 완료 상태로 저장합니다. 실제 결제 기능과 결제 MOCK API는 구현하지 않습니다.

주문 상세 조회는 주문 완료 화면에서 주문 결과를 확인하기 위한 API입니다.

주문 내역 조회는 M2 필수 화면이 아니므로 Optional로 분류합니다.

### 선물함

선물함 기능은 받은 선물 목록 조회, 미사용 선물함 조회, 사용완료 선물함 조회로 구성했습니다.

미사용/사용완료 탭은 `status` 쿼리 파라미터로 구분합니다.

실제 구현 관점에서는 `/api/users/{id}/gifts` 하나의 API에서 `status` 값을 선택적으로 받아 필터링하는 방식입니다.

### 선물 상세 및 사용 처리

선물 상세 조회는 상품 정보, 메시지, 바코드/QR 정보, 사용 상태를 확인하기 위한 API입니다.

기존 바코드 전용 조회 API는 삭제하고, 선물 상세 조회 응답에 `barcode`, `barcodeImageUrl`을 포함합니다.

선물 사용 처리는 선물 상태를 미사용에서 사용완료로 변경합니다.

익산 환승패스 테마에서는 선물 사용 처리를 버스 탑승 또는 검표 시 QR 사용 처리로 해석합니다.

만료 처리 로직은 M2 범위 아닙니다. 값만 보여주는 용도로 사용합니다.

## 화면별 필요한 API

| 화면 | 필요한 API |
| --- | --- |
| 회원가입 | `POST /api/users/signup` |
| 로그인 | `POST /api/users/login` |
| 홈 | `GET /api/products` |
| 상품 상세 | `GET /api/products/{id}` |
| 주문서 | `POST /api/orders` |
| 결제 완료 | `GET /api/orders/{id}` |
| 선물함 | `GET /api/users/{id}/gifts`, `GET /api/users/{id}/gifts?status=unused`, `GET /api/users/{id}/gifts?status=used` |
| 선물 사용 | `GET /api/gifts/{id}`, `PATCH /api/gifts/{id}/use` |

## 주요 응답 데이터 기준

| 기능 | 필요한 응답 데이터 |
| --- | --- |
| 상품 목록 조회 | productId, name, price, thumbnailUrl, category |
| 상품 상세 조회 | productId, name, price, description, thumbnailUrl, category |
| 주문 생성/선물 발급 | orderId, buyerId, receiverId, productId, totalPrice, paymentStatus, giftMessage, giftId |
| 주문 상세 조회 | orderId, buyer, receiver, product, paymentStatus, giftId |
| 받은 선물 목록 조회 | giftId, productId, productName, thumbnailUrl, brandName, senderName, status |
| 선물 상세 조회 | giftId, product, message, barcode, barcodeImageUrl, status, expiredAt, usedAt |
| 선물 사용 처리 | giftId, status, usedAt |


## 주문 생성 요청 예시

```json
{
  "productId": 1,
  "giftMessage": "생일 축하해!"
}
```

## 주문 생성 응답 예시

```json
{
  "status": 201,
  "message": "create_order_success",
  "data": {
    "orderId": 1,
    "productId": 1,
    "totalPrice": 4500,
    "paymentStatus": "paid",
    "giftMessage": "생일 축하해!",
    "giftId": 1,
    "createdAt": "2026-07-03T11:15:00.000Z"
  }
}
```

## API 상세 요약

### 회원

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 회원가입 | `POST /api/users/signup` | userId, email, name, phone, birthDate, gender | 201, 400, 409, 500 |
| 로그인 | `POST /api/users/login` | userId, email, name | 200, 400, 401, 500 |
| 로그아웃 | `POST /api/users/logout` | logout_success | 200, 401, 500 |
| 내 정보 조회 | `GET /api/users/me` | userId, email, name, phone, birthDate, gender | 200, 401, 500 |

### 상품

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 상품 목록 조회 | `GET /api/products` | productId, name, price, thumbnailUrl, category | 200, 500 |
| 상품 상세 조회 | `GET /api/products/{id}` | productId, name, price, description, thumbnailUrl, category | 200, 400, 404, 500 |

### 주문

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 주문 생성/선물 발급 | `POST /api/orders` | orderId, buyerId, receiverId, productId, totalPrice, paymentStatus, giftMessage, giftId | 201, 400, 401, 404, 500 |
| 주문 상세 조회 | `GET /api/orders/{id}` | orderId, buyer, receiver, product, paymentStatus, giftId | 200, 400, 401, 403, 404, 500 |
| 주문 내역 조회 | `GET /api/users/{id}/orders` | orderId, productId, productName, totalPrice, paymentStatus | 200, 400, 401, 403, 404, 500 |

### 선물함

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 받은 선물 목록 조회 | `GET /api/users/{id}/gifts` | giftId, productId, productName, thumbnailUrl, senderName, status | 200, 400, 401, 403, 404, 500 |
| 미사용 선물함 조회 | `GET /api/users/{id}/gifts?status=unused` | giftId, productId, productName, brandName, thumbnailUrl, status, barcode | 200, 400, 401, 403, 500 |
| 사용완료 선물함 조회 | `GET /api/users/{id}/gifts?status=used` | giftId, productId, productName, status, usedAt | 200, 400, 401, 403, 500 |

### 선물 상세 및 사용 처리

| 기능 | 요청 | 주요 응답 | 상태코드 |
| --- | --- | --- | --- |
| 선물 상세 조회 | `GET /api/gifts/{id}` | giftId, product, message, barcode, barcodeImageUrl, status, expiredAt, usedAt | 200, 400, 401, 403, 404, 500 |
| 선물 사용 처리 | `PATCH /api/gifts/{id}/use` | giftId, status, usedAt | 200, 400, 401, 403, 404, 500 |

## 익산 환승패스 테마 적용 기준

본 API 구조는 기존 선물하기 흐름을 유지합니다.

익산 환승패스 테마는 상품 데이터, 발급물, 사용처, 화면 문구를 치환하는 방식으로 반영합니다.

| 기존 선물하기 | 익산 환승패스 |
| --- | --- |
| 상품 | 버스 1일권, 환승패스, 승차권 묶음 |
| 상품 상세 설명 | 경유지, 소요시간, 환승 안내 |
| brandName | 운영 기관 또는 노선 이름 |
| barcode, barcodeImageUrl | 버스 탑승 시 제시하는 QR |
| 선물 사용 처리 | 탑승 또는 검표 시 사용 처리 |

실시간 버스 도착 정보, 실제 교통카드 연동, 외부 검표 인증은 M2 범위에 포함하지 않습니다.

## Auth 입력 검증 규칙

### 회원가입 `POST /api/auth/signup`

필수 입력값:
- email
- password
- name
- phone
- birthDate
- gender
- 약관 동의는 FE에서 필수 체크

이메일 규칙:
- `@` 포함
- 도메인에 `.` 포함
- 최상위 도메인 2자 이상
- `1@1`, `a@b.co` 같은 비정상 값 차단

비밀번호 규칙:
- 8자 이상
- 영문 + 숫자 포함
- 같은 문자 반복 불가
- 대표 약한 비밀번호 불가
- 이메일과 동일한 비밀번호 불가

실패 message:
- `missing_required_fields`
- `invalid_email_format`
- `weak_password`
- `already_registered_email`