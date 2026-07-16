# Backend Wiki

익산 환승패스 선물하기 프로젝트의 백엔드 구조, 인증 방식, API 처리 흐름, 데이터베이스 연동, 배포 방식을 정리한 문서입니다.

> 최종 업데이트: 2026-07-16  
> 기준 브랜치: `main`  
> 서버 진입점: `server/app.js`

## 1. Backend 개요

백엔드는 Node.js와 Express를 기반으로 구현했습니다.

Express 서버는 다음 역할을 함께 담당합니다.

- `public/`의 HTML·CSS·Vanilla JavaScript 정적 파일 제공
- 회원가입·로그인·로그아웃과 세션 인증
- 상품 목록·상세·검색 API 제공
- 주문 생성과 선물 교환권 발급
- 받은 선물·보낸 선물 조회
- 바코드 기반 패스 사용 완료 처리
- MySQL 연결 상태를 포함한 Health Check 제공

```mermaid
flowchart LR
    Browser[PC·모바일 브라우저]
    App[server/app.js]
    Middleware[세션·페이지 인증]
    Static[public 정적 화면]
    Router[Express Router]
    DB[MySQL]

    Browser --> App
    App --> Middleware
    Middleware --> Static
    Middleware --> Router
    Router --> DB
    DB --> Router
    Router --> Browser
```

## 2. 기술 스택

| 구분 | 기술 | 사용 목적 |
|---|---|---|
| Runtime | Node.js 22 | 서버 실행 환경 |
| Framework | Express 5 | HTTP 서버와 API Router |
| Database | MySQL | 사용자·상품·주문·선물 데이터 저장 |
| DB Client | `mysql2/promise` | Promise 기반 DB Pool·쿼리·트랜잭션 |
| Authentication | `express-session` | 로그인 세션 유지 |
| Password | `bcrypt` | 비밀번호 단방향 해시 |
| Environment | `dotenv` | `.env` 환경변수 주입 |
| Container | Docker·Docker Compose | Express 애플리케이션 컨테이너 실행 |
| Deployment | GitHub Actions·SSH | EC2 수동 배포 자동화 |

## 3. 프로젝트 구조

```text
server/
├─ app.js                 # Express 서버 진입점
├─ db.js                  # MySQL Connection Pool
├─ middleware/
│  ├─ auth.js             # API 로그인 검사
│  └─ pageAuth.js         # 보호 HTML 접근 검사
├─ routes/
│  ├─ auth.js             # 회원가입·로그인·로그아웃·내 정보
│  ├─ products.js         # 상품 목록·검색·상세
│  ├─ orders.js           # 주문 생성·선물 발급·보낸 선물
│  └─ gifts.js            # 받은 선물·상세·사용 완료
└─ utils/
   └─ response.js         # 공통 JSON 응답

db/
├─ schema.sql             # users·products·orders·gifts 스키마
├─ seed.sql               # 초기 상품 데이터
└─ migrations/            # 비회원 선물 및 수신자 이름 관련 변경
```

## 4. Express 요청 처리 순서

`server/app.js`는 미들웨어와 Router를 다음 순서로 등록합니다.

1. `express.json()`으로 JSON Body 파싱
2. `express-session`으로 로그인 세션 설정
3. `requireLoginForHtmlPage`로 보호 HTML 접근 검사
4. `express.static()`으로 `public/` 정적 파일 제공
5. 기능별 API Router 등록
6. `/api/health` Health Check 등록
7. 등록되지 않은 `/api/*` 요청을 공통 404로 처리

Router Prefix는 다음과 같습니다.

```js
app.use('/api/auth', authRouter);
app.use('/api/products', productsRouter);
app.use('/api/orders', ordersRouter);
app.use('/api/gifts', giftsRouter);
```

## 5. 공통 API 응답 형식

API 성공 응답:

```json
{
  "status": 200,
  "message": "get_products_success",
  "data": {}
}
```

API 실패 응답:

```json
{
  "status": 400,
  "message": "invalid_product_id",
  "data": null
}
```

공통 응답은 `server/utils/response.js`의 `sendSuccess`, `sendError`를 사용합니다.

## 6. 세션 인증

### 세션 설정

```js
session({
  name: 'iksan.sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 2,
  },
});
```

- 브라우저에는 `iksan.sid` 세션 식별 쿠키만 저장합니다.
- 실제 로그인 사용자 정보는 서버 세션의 `req.session.user`에 저장합니다.
- 쿠키는 JavaScript에서 접근할 수 없도록 `httpOnly`를 사용합니다.
- 세션 유지 시간은 2시간입니다.
- 로그인 성공 시 `req.session.regenerate()`로 세션 ID를 새로 발급합니다.
- 로그아웃 시 `req.session.destroy()`로 세션을 제거합니다.

세션에는 최소 사용자 정보만 저장합니다.

```js
req.session.user = {
  userId: user.id,
  email: user.email,
  name: user.name,
};
```

### API 인증 미들웨어

로그인이 필요한 API는 `requireLogin`을 사용합니다.

```js
function requireLogin(req, res, next) {
  if (!req.session || !req.session.user) {
    return sendError(res, 401, 'login_required');
  }

  return next();
}
```

URL에 사용자 ID를 직접 노출하지 않고 세션의 `userId`로 현재 사용자를 식별합니다.

### HTML 페이지 인증

정적 HTML을 보내기 전에 `pageAuth.js`가 로그인 여부를 확인합니다.

공개 페이지:

- `/`
- `/index.html`
- `/login.html`
- `/signup.html`
- `/passes.html`
- `/product.html`
- `/search.html`

공개 목록에 없는 HTML은 기본적으로 보호 페이지이며, 비로그인 사용자는 `/login.html`로 302 이동합니다.

> HTML 보호는 화면 노출을 막는 역할입니다. 실제 사용자 데이터 보호는 API의 `requireLogin`과 DB 조회 조건으로 다시 검사합니다.

## 7. Auth API 검증 기준

회원가입 검증은 FE와 BE 양쪽에서 처리합니다.

### FE 검증

- 사용자에게 빠르게 안내하기 위한 1차 검증
- 잘못된 입력을 API 호출 전에 안내

### BE 검증

- API 직접 호출과 FE 검증 우회를 고려한 최종 검증
- DB 저장 전 필수값과 데이터 형식 확인
- 중복 이메일 검사
- 비밀번호 평문 저장 방지

### 회원가입 입력 규칙

| 항목 | 검증 기준 |
|---|---|
| 이메일 | 공백 제거 후 소문자 변환, 이메일 형식, 로컬·메인 도메인 최소 2자 |
| 비밀번호 | 8자 이상, 영문과 숫자 포함, 단일 문자 반복·약한 비밀번호·이메일과 동일한 값 차단 |
| 이름 | 필수값 |
| 전화번호 | 필수값 |
| 생년월일 | `YYYY-MM-DD`, 1900년 이후, 실제 존재 날짜, 미래 날짜 불가 |
| 성별 | `M`, `F`만 허용 |

비밀번호는 bcrypt salt round 10으로 해시한 뒤 `users.password`에 저장합니다.

```js
const passwordHash = await bcrypt.hash(password, 10);
```

로그인 시에는 평문 비밀번호를 DB 값과 직접 비교하지 않고 `bcrypt.compare()`를 사용합니다.

```js
const passwordMatched = await bcrypt.compare(password, user.password);
```

계정 존재 여부가 노출되지 않도록 이메일이 없거나 비밀번호가 틀린 경우 모두 `invalid_email_or_password`를 반환합니다.

## 8. API 목록

| Method | Endpoint | 인증 | 설명 |
|---|---|---:|---|
| POST | `/api/auth/signup` | 불필요 | 회원가입 |
| POST | `/api/auth/login` | 불필요 | 로그인·세션 생성 |
| POST | `/api/auth/logout` | 불필요 | 로그아웃·세션 제거 |
| GET | `/api/auth/me` | 필요 | 현재 로그인 사용자 조회 |
| GET | `/api/products` | 불필요 | 상품 목록·카테고리·검색 |
| GET | `/api/products/:id` | 불필요 | 상품 상세 조회 |
| POST | `/api/orders` | 필요 | 주문 생성과 선물 발급 |
| GET | `/api/orders/sent` | 필요 | 보낸 선물 주문 조회 |
| GET | `/api/orders/:id` | 필요 | 주문 완료 상세 조회 |
| GET | `/api/gifts` | 필요 | 받은 선물 목록 조회 |
| GET | `/api/gifts/:id` | 필요 | 받은 선물 상세 조회 |
| PATCH | `/api/gifts/:id/use` | 필요 | 미사용 선물을 사용 완료로 변경 |
| GET | `/api/health` | 불필요 | 서버·DB 연결 상태 확인 |

자세한 Request·Response는 [[API 명세서 (최종)]]을 참고합니다.

## 9. 상품 조회와 검색

상품 목록 API는 다음 Query Parameter를 지원합니다.

```text
GET /api/products
GET /api/products?category=basic
GET /api/products?category=transfer
GET /api/products?category=special
GET /api/products?keyword=시내버스
GET /api/products?category=basic&keyword=익산
```

화면의 상위 분류는 DB의 세부 카테고리 목록으로 변환합니다.

| 상위 분류 | DB category 예시 |
|---|---|
| `basic` | `daily_pass`, `monthly_pass`, `youth_pass`, `welfare_pass` 등 |
| `transfer` | `multi_pass`, `weekend_pass`, `night_pass`, `transfer-pass` 등 |
| `special` | `taxi`, `bike`, `tour_pass`, `parking`, `giftcard` 등 |

검색어는 다음 기준으로 처리합니다.

- 공백 제거 후 1~100자만 허용
- SQL 문자열에 직접 연결하지 않고 `?` Parameter Binding 사용
- `%`, `_`, `\`를 Escape해 LIKE 와일드카드 오용 방지
- 검색 결과가 없으면 오류가 아니라 HTTP 200과 빈 배열 반환

`USE_DUMMY_PRODUCTS=true`는 MySQL이 없는 로컬 화면 연동에서만 사용하는 임시 옵션입니다. 운영 기본 경로는 MySQL `products` 테이블 조회입니다.

## 10. 주문 생성과 선물 발급

`POST /api/orders`는 하나의 요청에서 주문과 선물 교환권을 함께 생성합니다.

```mermaid
flowchart TD
    Request[주문 요청]
    Login[세션 사용자 확인]
    Receiver[수신자 조회]
    Product[상품 조회]
    Order[orders INSERT]
    Gift[gifts INSERT]
    Commit[COMMIT]
    Rollback[ROLLBACK]

    Request --> Login
    Login --> Receiver
    Receiver --> Product
    Product --> Order
    Order --> Gift
    Gift --> Commit
    Login -. 실패 .-> Rollback
    Receiver -. 실패 .-> Rollback
    Product -. 실패 .-> Rollback
    Order -. 실패 .-> Rollback
    Gift -. 실패 .-> Rollback
```

주문과 선물은 반드시 같이 성공하거나 같이 실패해야 하므로 MySQL Transaction을 사용합니다.

```js
const connection = await pool.getConnection();
await connection.beginTransaction();

// orders INSERT
// gifts INSERT

await connection.commit();
```

중간 단계에서 오류가 발생하면 `rollback()`을 호출해 부분 저장을 방지합니다.

### 본인 구매

- `orders.buyer_id`와 `orders.receiver_id`가 현재 로그인 사용자
- 사용자 이름·전화번호를 주문 당시 수신 정보로 저장
- 별도의 문자 전달 과정 없음

### 친구 선물

- 입력된 전화번호를 정규화한 뒤 활성 회원을 조회
- 전화번호가 회원 한 명과 일치하면 해당 회원의 `receiver_id`와 연결
- 회원이 없거나 번호가 중복되면 `receiver_id = NULL`로 저장
- 실제 전달 대상은 `orders.receiver_name`, `orders.receiver_phone`에 보관
- 자신의 번호를 친구 선물 수신자로 입력하는 요청은 차단

### 현재 문자 발송 범위

실제 SMS 외부 API는 연결하지 않았습니다. 친구 선물 응답에는 다음과 같이 Mock 전달 상태를 반환합니다.

```json
{
  "channel": "sms",
  "status": "mock_sent",
  "recipientPhone": "010-****-1234"
}
```

## 11. 선물 조회와 사용 처리

선물함 API는 URL의 사용자 ID가 아니라 로그인 세션의 `userId`로 데이터를 조회합니다.

```text
GET /api/gifts?status=unused
GET /api/gifts?status=used
```

- 허용 상태: `unused`, `used`
- 다른 사용자의 선물 접근을 막기 위해 `gift_id`와 `receiver_id`를 함께 확인
- 사용 완료 시 `status = 'used'`, `used_at = NOW()`를 함께 갱신
- 이미 사용한 선물은 `already_used_gift`로 차단

```sql
UPDATE gifts
SET status = 'used',
    used_at = NOW(),
    updated_at = NOW()
WHERE id = ?
  AND receiver_id = ?;
```

## 12. 데이터베이스 연결

`server/db.js`는 `mysql2/promise` Connection Pool을 생성합니다.

```js
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT || 3306),
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
});
```

핵심 테이블:

| 테이블 | 역할 |
|---|---|
| `users` | 회원·로그인·프로필 정보 |
| `products` | 환승패스 상품 카탈로그 |
| `orders` | 구매자·수신자·상품·결제 상태·선물 메시지 |
| `gifts` | 발급된 교환권·바코드·사용 상태 |

주요 무결성 규칙:

- `users.email` UNIQUE
- `gifts.order_id` UNIQUE: 주문 1건당 선물 1건
- `gifts.barcode` UNIQUE
- `orders`와 `gifts`의 `receiver_id`는 비회원 선물을 위해 NULL 허용
- 사용자·상품·주문·선물 관계는 Foreign Key로 연결

자세한 관계는 [[ERD 설계]]와 [[데이터베이스 스키마]]를 참고합니다.

## 13. 환경변수

`.env`는 Git에 커밋하지 않으며 로컬·EC2 실행 환경에만 둡니다.

```dotenv
PORT=3000
SESSION_SECRET=change_this_secret

DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name

USE_DUMMY_PRODUCTS=false
```

| 환경변수 | 설명 |
|---|---|
| `PORT` | Express 서버 포트 |
| `SESSION_SECRET` | 세션 서명 비밀값 |
| `DB_HOST` | MySQL Host |
| `DB_PORT` | MySQL Port, 기본 3306 |
| `DB_USER` | MySQL 사용자 |
| `DB_PASSWORD` | MySQL 비밀번호 |
| `DB_NAME` | 데이터베이스 이름 |
| `USE_DUMMY_PRODUCTS` | 로컬 상품 Dummy 응답 여부 |
| `DOCKER_APP_PORT` | Docker Compose 앱 포트, 기본 3001 |

> 코드에는 개발 편의를 위한 `SESSION_SECRET` 기본값이 있지만, 운영 EC2에서는 반드시 충분히 긴 별도 값을 환경변수로 설정해야 합니다.

## 14. 로컬 실행

```bash
npm install
npm start
```

개발 중 파일 변경 감지가 필요하면 다음 명령을 사용합니다.

```bash
npm run dev
```

실행 전 확인 사항:

1. `.env` 작성
2. MySQL 실행
3. `db/schema.sql` 적용
4. 필요 시 `db/seed.sql` 적용
5. `/api/health` 응답 확인

```bash
curl http://127.0.0.1:3000/api/health
```

## 15. Docker·EC2 운영 구조

현재 운영 구조는 EC2 호스트의 Nginx와 MySQL을 유지하고 Express 애플리케이션만 Docker로 실행합니다.

```text
사용자 브라우저
  → HTTPS
  → EC2 호스트 Nginx :80·443
  → Docker Node.js·Express :3001
  → EC2 호스트 MySQL 127.0.0.1:3306
```

Docker 구성:

- Base Image: `node:22-bookworm-slim`
- `npm ci --omit=dev`로 운영 의존성만 설치
- non-root `node` 사용자로 실행
- Container Name: `iksanpass-app`
- `network_mode: host`
- 기본 실행 포트: 3001
- `.env`는 이미지에 넣지 않고 실행 시 주입
- `restart: unless-stopped`
- `/api/health` 기반 Docker Health Check

MySQL은 애플리케이션 컨테이너에 포함하지 않습니다. 동일한 EC2 호스트에서 실행되지만 Docker 앱과 분리되어 있습니다.

자세한 내용은 [`docs/DEPLOY_DOCKER.md`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/docs/DEPLOY_DOCKER.md)를 참고합니다.

## 16. GitHub Actions 배포

배포 Workflow는 `workflow_dispatch`로만 실행합니다.

> Push 자동 배포가 아니라 GitHub Actions 화면에서 버튼을 누르는 수동 실행 방식입니다.

```text
개발자 수동 실행
  → GitHub Actions
  → SSH로 EC2 접속
  → main 최신 코드 반영
  → docker compose build
  → docker compose up -d --wait
  → /api/health 확인
```

EC2에서 실행하는 핵심 명령:

```bash
git fetch origin main
git switch main
git pull --ff-only origin main

sudo docker compose config -q
sudo docker compose build
sudo docker compose up -d --wait --wait-timeout 90

curl -fsS http://127.0.0.1:3001/api/health
```

GitHub Secrets:

| Secret | 설명 |
|---|---|
| `SSH_PRIVATE_KEY_B64` | Base64로 인코딩한 EC2 SSH 개인키 |
| `SERVER_HOST` | EC2 Host |
| `SERVER_USER` | EC2 SSH 사용자 |

## 17. Health Check

`GET /api/health`는 Express 서버뿐 아니라 MySQL 연결도 함께 검사합니다.

정상 응답 예시:

```json
{
  "status": "ok",
  "message": "server is running",
  "db": {
    "result": 1
  }
}
```

DB 연결이 실패하면 HTTP 500을 반환합니다.

Docker Compose는 컨테이너 시작 직후 바로 배포 성공으로 판단하지 않고, `healthy` 상태가 될 때까지 최대 90초 기다립니다.

## 18. 보안·무결성 처리

- 비밀번호는 bcrypt 해시만 저장
- 로그인 성공 시 세션 ID 재발급
- 세션 쿠키에 `httpOnly`, `sameSite=lax` 적용
- 사용자 입력은 SQL 문자열에 직접 연결하지 않고 Parameter Binding 사용
- LIKE 검색어의 `%`, `_`, `\` Escape
- URL의 사용자 ID 대신 로그인 세션 사용자 사용
- 주문·선물 상세 조회 시 현재 사용자가 구매자 또는 수신자인지 검사
- 선물 상세·사용 처리 시 `gift_id + receiver_id` 동시 검사
- 주문 생성과 선물 발급을 하나의 DB Transaction으로 처리
- `gifts.order_id` UNIQUE로 중복 교환권 발급 방지
- 비밀번호와 내부 관리 필드는 API 응답에서 제외

## 19. 주요 에러 메시지

| HTTP | message | 의미 |
|---:|---|---|
| 400 | `missing_required_fields` | 필수값 누락 |
| 400 | `invalid_email_format` | 이메일 형식 오류 |
| 400 | `weak_password` | 비밀번호 강도 부족 |
| 400 | `invalid_birth_date` | 생년월일 형식·범위 오류 |
| 400 | `invalid_category` | 허용하지 않은 상품 카테고리 |
| 400 | `invalid_keyword` | 검색어 형식·길이 오류 |
| 400 | `invalid_product_id` | 잘못된 상품 ID |
| 400 | `invalid_receiver_phone` | 수신자 전화번호 오류 |
| 400 | `cannot_gift_to_self_as_friend` | 자신의 번호로 친구 선물 시도 |
| 400 | `already_used_gift` | 이미 사용 완료한 선물 |
| 401 | `login_required` | 로그인 세션 필요 |
| 401 | `invalid_email_or_password` | 로그인 정보 불일치 |
| 404 | `not_found_product` | 상품 없음 |
| 404 | `not_found_order` | 주문 없음 또는 접근 권한 없음 |
| 404 | `not_found_gift` | 선물 없음 또는 접근 권한 없음 |
| 409 | `already_registered_email` | 가입된 이메일 |
| 500 | `internal_server_error` | 서버 내부 오류 |

## 20. 현재 구현 범위와 제한

- 실제 결제 PG는 연결하지 않았으며 주문 생성 시 결제 상태를 `paid`로 저장합니다.
- 실제 SMS 서비스는 연결하지 않았으며 `mock_sent` 상태를 반환합니다.
- 상품 Dummy 분기는 로컬 UI 연동용으로만 유지합니다.
- 별도 세션 Store를 설정하지 않았으므로 다중 인스턴스 확장 시 Redis 등 외부 세션 Store가 필요합니다.
- 운영 DB는 Docker 앱과 분리된 EC2 호스트 MySQL을 사용합니다.
- GitHub Actions는 Push 자동 배포가 아닌 `workflow_dispatch` 수동 배포입니다.

## 21. 트러블슈팅 요약

### 304 Not Modified

상품 API가 304로 표시되는 것은 브라우저 캐시 검증에 따른 정상 응답일 수 있습니다. 화면 표시 여부를 확인하고 필요하면 Disable cache 또는 강력 새로고침을 사용합니다.

### 로컬 MySQL 연결 실패

MySQL이 설치·실행되지 않으면 인증·주문·선물 API는 DB 연결 오류를 반환합니다. 로컬 MySQL 또는 EC2 DB 테스트 환경을 먼저 준비합니다.

### Nodemon 프로세스 중복

자식 Node 프로세스만 종료하면 Nodemon이 다시 실행할 수 있습니다. 포트 점유 PID와 부모 프로세스 트리를 함께 확인합니다.

### GitHub Actions SSH Key 오류

여러 줄 PEM Key를 Secret에 그대로 넣을 때 줄바꿈이 손상될 수 있으므로 Base64 한 줄 문자열로 저장하고 Workflow에서 복원합니다.

### 컨테이너 시작 직후 Health Check 실패

컨테이너 실행과 애플리케이션 준비 완료는 다릅니다. `docker compose up -d --wait --wait-timeout 90`으로 `healthy` 상태를 기다린 뒤 `/api/health`를 호출합니다.

자세한 기록은 [`docs/BE/TROUBLESHOOTING.md`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/docs/BE/TROUBLESHOOTING.md)를 참고합니다.

## 22. 관련 코드·문서

- [`server/app.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/app.js)
- [`server/db.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/db.js)
- [`server/routes/auth.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/routes/auth.js)
- [`server/routes/products.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/routes/products.js)
- [`server/routes/orders.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/routes/orders.js)
- [`server/routes/gifts.js`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/server/routes/gifts.js)
- [`db/schema.sql`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/db/schema.sql)
- [`Dockerfile`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/Dockerfile)
- [`docker-compose.yml`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/docker-compose.yml)
- [`deploy-docker.yml`](https://github.com/adapterz/wku-2026-1-kakao-shop/blob/main/.github/workflows/deploy-docker.yml)
- [[API 명세서 (최종)]]
- [[ERD 설계]]
- [[Database Wiki]]
- [[Cloud Wiki]]

