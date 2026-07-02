# API 명세서

## API 설계 원본

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?gid=467895615#gid=467895615

## 검토 목적

- M2 핵심 선물 흐름에 필요한 API가 빠짐없이 정의되었는지 확인합니다.
- FE 화면 구현에 필요한 응답 데이터가 충분한지 확인합니다.
- BE 구현 시 요청값과 응답 형식이 명확한지 확인합니다.
- DB 설계 전에 API 기준 데이터 흐름이 자연스러운지 확인합니다.
- M2 필수 기능과 M3 이후 선택 기능을 구분합니다.

## M2 핵심 흐름

회원가입 → 로그인 → 상품 목록 조회 → 상품 상세 조회 → 주문 생성 → 결제 MOCK 처리 → 받은 선물함 조회 → 선물 상세 조회 → 바코드 조회 → 선물 사용 처리

## API 목록

| 분류 | 기능 | Method | URL | 비고 |
| --- | --- | --- | --- | --- |
| 회원 | 회원가입 | POST | /users/signup | 사용자 계정 생성 |
| 회원 | 로그인 | POST | /users/login | 로그인 세션 생성 |
| 회원 | 로그아웃 | POST | /users/logout | 로그인 세션 만료 |
| 회원 | 내 정보 조회 | GET | /users/me | 현재 로그인 사용자 정보 조회 |
| 상품 | 상품 목록 조회 | GET | /products | 홈 상품 목록 조회 |
| 상품 | 상품 상세 조회 | GET | /products/{id} | 상품 상세 화면 조회 |
| 주문 | 주문 생성 | POST | /orders | 상품, 수신자, 메시지를 바탕으로 주문 생성 |
| 주문 | 주문 상세 조회 | GET | /orders/{id} | 주문 완료 화면 확인용 |
| 주문 | 주문 내역 조회 | GET | /users/{id}/orders | M2 필수 여부 검토 필요 |
| 결제 | 결제 MOCK 처리 | POST | /payments/mock | 실제 결제 없이 결제 성공 처리 |
| 선물함 | 받은 선물 목록 조회 | GET | /users/{id}/gifts | 받은 선물 전체 조회 |
| 선물함 | 미사용 선물함 조회 | GET | /users/{id}/gifts?status=unused | 미사용 탭 조회 |
| 선물함 | 사용완료 선물함 조회 | GET | /users/{id}/gifts?status=used | 사용완료 탭 조회 |
| 선물 | 선물 상세 조회 | GET | /gifts/{id} | 선물 상세 정보 및 메시지 확인 |
| 바코드 | 바코드 조회 | GET | /gifts/{id}/barcode | 바코드 번호/이미지 조회 |
| 바코드 | 선물 사용 처리 | PATCH | /gifts/{id}/use | 선물 상태를 used로 변경 |

## 기능별 검토 내용

### 회원

회원가입, 로그인, 로그아웃, 내 정보 조회 API를 포함합니다.

검토할 내용:

- 회원가입 요청값이 충분한가?
- 로그인 후 세션 유지 방식이 명확한가?
- 내 정보 조회 API가 FE에서 로그인 상태 확인에 충분한가?
- 응답에서 비밀번호 또는 민감 정보가 노출되지 않는가?

### 상품

상품 목록과 상품 상세 조회 API를 포함합니다.

검토할 내용:

- 상품 목록 카드에 필요한 데이터가 응답에 포함되어 있는가?
- 상품 상세 화면에 필요한 가격, 설명, 이미지 정보가 충분한가?
- `thumbnailUrl`, `imageUrl` 등 이미지 필드명이 통일되어야 하는가?
- `brandName`이 상품 목록/상세 응답에 필요한가?

### 주문

주문 생성과 주문 상세 조회 API를 포함합니다.

검토할 내용:

- 주문 생성 요청에 `buyer_id`, `receiver_id`, `product_id`, `giftMessage`가 필요한가?
- `buyer_id`를 요청 body로 받을지, 로그인 세션에서 가져올지 결정이 필요한가?
- 선물 메시지 필드명을 `giftMessage`로 통일할지 `message`로 통일할지 확인이 필요한가?
- 주문 상세 조회가 M2 주문 완료 화면에 필요한가?
- 주문 내역 조회는 M2 필수인지, M3 선택 기능인지 확인이 필요한가?

### 결제

실제 결제 연동은 하지 않고, 결제 MOCK API를 사용합니다.

검토할 내용:

- `/payments/mock` API가 M2 흐름에 필요한가?
- 주문 생성 직후 상태와 결제 완료 후 상태가 API 흐름상 명확한가?
- 결제 성공 시 선물 발급까지 함께 처리하는 흐름이 적절한가?
- 이미 결제된 주문을 다시 결제하는 경우의 에러 처리가 필요한가?

### 선물함

받은 선물 목록, 미사용 선물함, 사용완료 선물함 조회 API를 포함합니다.

검토할 내용:

- 받은 선물 목록 조회만 두고 FE에서 `status`로 탭을 나눌지 확인이 필요합니다.
- `?status=unused`, `?status=used` 쿼리 API를 별도로 유지할지 확인이 필요합니다.
- 선물함 카드에 필요한 `productName`, `brandName`, `imageUrl`, `senderName`, `status`가 충분한지 확인이 필요합니다.
- 미사용/사용완료 응답 필드 구조를 동일하게 맞출지 확인이 필요합니다.

### 선물 상세

선물 상세 조회 API를 포함합니다.

검토할 내용:

- 선물 상세 화면에 상품 정보, 보낸 사람, 받은 사람, 메시지, 바코드, 사용 상태가 필요한가?
- 주문 생성 시 저장한 메시지를 선물 상세에서 불러오는 구조가 명확한가?
- 선물 상세 조회 권한은 받은 사람 기준으로 제한해야 하는가?

### 바코드

바코드 조회와 선물 사용 처리 API를 포함합니다.

검토할 내용:

- 바코드 조회 API와 선물 사용 처리 API의 역할이 구분되어 있는가?
- 바코드 조회는 단순 조회만 담당하는가?
- 선물 사용 처리는 `PATCH /gifts/{id}/use`에서 처리하는가?
- 이미 사용된 선물을 다시 사용하려는 경우 에러 처리가 필요한가?
- 사용 처리 후 `usedAt`을 응답에 포함하는 것이 적절한가?

## 주요 검토 포인트

### 1. 주문 생성 API 이름

현재 설계 시트에는 `주문 생성/선물 발급`으로 표현되어 있습니다.

다만 결제 MOCK 이후 선물이 발급되는 흐름이라면, API 이름은 아래처럼 정리하는 것이 더 자연스러울 수 있습니다.

- 주문 생성
- 주문 생성 및 선물 메시지 저장

검토 필요:

- 선물 발급 시점이 주문 생성 시점인지, 결제 MOCK 성공 시점인지 확인

### 2. 선물함 조회 방식

현재 설계에는 아래 API가 모두 포함되어 있습니다.

- GET /users/{id}/gifts
- GET /users/{id}/gifts?status=unused
- GET /users/{id}/gifts?status=used

검토 필요:

- 전체 선물 목록만 조회하고 FE에서 status로 탭을 나눌지
- status query를 사용해 BE에서 필터링할지
- 두 방식을 모두 둘 필요가 있는지

### 3. 주문 내역 조회의 M2 포함 여부

현재 API 목록에는 `GET /users/{id}/orders`가 포함되어 있습니다.

검토 필요:

- 주문 내역 조회가 M2 필수 흐름에 포함되는지
- 주문 완료 화면 확인용으로 `GET /orders/{id}`만 있으면 충분한지
- 주문 내역 목록은 M3 이후 선택 기능으로 분리할지

### 4. 필드명 통일

현재 요청/응답에서 snake_case와 camelCase가 섞여 있습니다.

검토 필요:

- API 요청/응답은 camelCase로 통일할지
- DB 컬럼은 snake_case로 갈지
- `giftMessage`, `gift_message`, `message` 중 API 필드명을 무엇으로 통일할지
- `thumbnailUrl`과 `imageUrl` 중 무엇을 사용할지

## M2 필수 여부 검토

### M2 필수로 보는 API

- POST /users/signup
- POST /users/login
- POST /users/logout
- GET /users/me
- GET /products
- GET /products/{id}
- POST /orders
- GET /orders/{id}
- POST /payments/mock
- GET /users/{id}/gifts
- GET /gifts/{id}
- GET /gifts/{id}/barcode
- PATCH /gifts/{id}/use

### M2 필수 여부 확인이 필요한 API

- GET /users/{id}/orders
- GET /users/{id}/gifts?status=unused
- GET /users/{id}/gifts?status=used

## 검토 체크리스트

### API 흐름 검토

- [ ] 회원가입 → 로그인 → 상품 조회 → 주문 생성 → 결제 MOCK → 선물함 조회 → 선물 사용 흐름이 끊기지 않는가?
- [ ] 주문 생성 후 결제 MOCK 처리까지의 흐름이 자연스러운가?
- [ ] 선물 발급 시점이 명확한가?
- [ ] 선물 사용 처리는 별도 API로 분리되어 있는가?

### FE 화면 기준 검토

- [ ] 상품 목록 화면에 필요한 응답 필드가 충분한가?
- [ ] 상품 상세 화면에 필요한 응답 필드가 충분한가?
- [ ] 주문 완료 화면에 필요한 응답 필드가 충분한가?
- [ ] 선물함 카드에 필요한 상품명, 이미지, 브랜드명, 상태가 충분한가?
- [ ] 선물 상세 화면에 필요한 메시지, 보낸 사람, 바코드 정보가 충분한가?

### API 설계 기준 검토

- [ ] URL 규칙이 일관적인가?
- [ ] 상태코드가 적절한가?
- [ ] 에러 메시지 형식이 통일되어 있는가?
- [ ] 인증이 필요한 API가 구분되어 있는가?
- [ ] 권한 확인이 필요한 API가 구분되어 있는가?
- [ ] M2와 M3 범위가 구분되어 있는가?

### 필드명 검토

- [ ] request body 필드명이 통일되어 있는가?
- [ ] response data 필드명이 통일되어 있는가?
- [ ] `imageUrl`과 `thumbnailUrl` 중 하나로 통일할 필요가 있는가?
- [ ] `giftMessage`와 `message` 중 하나로 통일할 필요가 있는가?
- [ ] `buyer_id`, `receiver_id`, `product_id`를 API에서도 snake_case로 받을지 결정했는가?

## 검토 요청 문장

위 API 설계는 ERD 설계 전 단계에서 검토를 받기 위한 초안입니다.

검토 후 API 범위, 요청/응답 필드, 상태코드, M2 필수 여부를 확정한 뒤 ERD 설계에 반영할 예정입니다.