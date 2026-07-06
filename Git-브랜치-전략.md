# Git 브랜치 전략

## 기본 원칙

`main` 브랜치는 최종 안정본 기준으로 사용합니다.

`develop` 브랜치는 각 기능 개발 결과를 통합하는 기준 브랜치로 사용합니다.

기능 작업은 `develop`에서 분기한 작업 브랜치에서 진행합니다.

작업 브랜치는 작업 중에만 유지하고, `develop`에 머지된 뒤에는 삭제합니다.

## 브랜치 역할

| 브랜치 | 역할 |
| --- | --- |
| `main` | 마일스톤 단위 최종본 |
| `develop` | 기능 개발 결과 통합 브랜치 |
| `feature/작업명` | 기능 개발 작업 브랜치 |
| `docs/작업명` | 문서 작업 브랜치 |
| `chore/작업명` | 설정, 폴더 구조, 환경 작업 브랜치 |
| `bugfix/작업명` | 버그 수정 브랜치 |

## 브랜치 흐름

`main`  
└─ `develop`  
　　├─ `feature/작업명`  
　　├─ `docs/작업명`  
　　├─ `chore/작업명`  
　　└─ `bugfix/작업명`

## 브랜치 이름 규칙

| 유형 | 형식 | 예시 |
| --- | --- | --- |
| 기능 개발 | `feature/이름` | `feature/products-api` |
| 문서 작업 | `docs/이름` | `docs/wiki-guide` |
| 환경 설정 | `chore/이름` | `chore/init-project` |
| 버그 수정 | `bugfix/이름` | `bugfix/login-error` |

## 작업 순서

1. `develop` 최신 상태를 받습니다.
2. `develop`에서 작업 브랜치를 생성합니다.
3. 작업 후 commit, push 합니다.
4. GitHub에서 `develop`을 대상으로 PR을 생성합니다.
5. 팀원이 확인 후 `develop`에 merge합니다.
6. merge가 완료되면 작업 브랜치를 삭제합니다.
7. `main`에는 마일스톤 완료 시점에만 merge합니다.

## PR 기준

작업 결과는 `main`이나 `develop`에 직접 push하지 않고 PR로 반영합니다.

| 작업 브랜치 | PR 대상 |
| --- | --- |
| `feature/작업명` | `develop` |
| `docs/작업명` | `develop` |
| `chore/작업명` | `develop` |
| `bugfix/작업명` | `develop` |
| `develop` | `main` |

`develop → main` PR은 M1, M2처럼 마일스톤이 완료되었을 때 진행합니다.

## 브랜치 삭제 규칙

작업 브랜치는 `develop`에 merge된 뒤 삭제합니다.

브랜치 삭제는 작업 내용을 삭제하는 것이 아니라, 작업용 브랜치 이름만 정리하는 것입니다.

merge된 작업 내용은 `develop`에 남고, 이후 마일스톤 완료 시 `main`에도 반영됩니다.

예시:

1. `feature/products-api` 작업 완료
2. `develop`으로 PR 생성
3. 확인 후 merge
4. `feature/products-api` 브랜치 삭제

## main 반영 기준

`main`은 항상 안정적인 최종본 기준으로 유지합니다.

기능 하나가 끝날 때마다 `main`에 merge하지 않고, 마일스톤 완료 시점에만 `develop` 내용을 `main`에 반영합니다.

| 시점 | 처리 |
| --- | --- |
| M0 기본 세팅 완료 | 필요 시 `develop → main` 반영 |
| M1 상품 조회 흐름 완료 | `develop → main` 반영 |
| M2 핵심 선물 흐름 완료 | `develop → main` 반영 |

## 기록 기준

PR 기록은 GitHub Pull requests에 남기므로 Wiki에 별도로 복사하지 않습니다.

작업 관련 기록은 아래 기준으로 남깁니다.

| 기록 대상 | 작성 위치 |
| --- | --- |
| 코드 변경 이유 | PR 설명 |
| 작업 단위와 담당자 | Issue 또는 GitHub Project |
| 설계와 팀 규칙 | Wiki |
| 개인 작업 기록 | `docs/닉네임/DEVLOG.md` |
| 에러 해결 기록 | `docs/닉네임/TROUBLESHOOTING.md` |