# Git 브랜치 전략

## 기본 원칙

main 브랜치는 최종 안정본 기준으로 사용합니다.

develop 브랜치는 기능 개발 결과를 통합하는 기준 브랜치로 사용합니다.

기능 작업은 develop에서 분기한 feature 브랜치에서 진행합니다.

## 브랜치 흐름

main ← develop ← feature/작업명

## 브랜치 이름 규칙

| 유형 | 형식 | 예시 |
| --- | --- | --- |
| 기능 개발 | feature/이름 | feature/db-schema |
| 문서 작업 | docs/이름 | docs/wiki-setup |
| 환경 설정 | chore/이름 | chore/init-project |
| 버그 수정 | bugfix/이름 | bugfix/login-error |

## 작업 순서

1. develop 최신 상태를 받습니다.
2. develop에서 작업 브랜치를 생성합니다.
3. 작업 후 commit, push 합니다.
4. GitHub에서 develop을 대상으로 PR을 생성합니다.
5. 팀원이 확인 후 develop에 merge합니다.
6. main에는 최종 안정본만 merge합니다.