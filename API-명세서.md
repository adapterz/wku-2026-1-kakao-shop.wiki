# API 명세서

## 문서 목적

FE와 BE가 같은 요청/응답 기준으로 개발하기 위해 API 명세서를 관리합니다.

## 작성 기준

- M2 핵심 선물 흐름 기준으로 작성합니다.
- 검색, 찜, 후기 등 선택 기능 API는 M2 완료 후 추가합니다.
- 요청 URL, Method, Body, Response Status Code, Response JSON을 함께 기록합니다.

## API 설계 링크

- Google Sheet: https://docs.google.com/spreadsheets/d/1jYZWidDVTHMXt_ER3BXf831VzcXIv8CYNg1_E8YXP1A/edit?usp=sharing

## 핵심 API 범위

- 회원가입
- 로그인
- 내 정보 조회
- 상품 목록 조회
- 상품 상세 조회
- 주문 생성
- 주문 상세 조회
- 받은 선물함 조회
- 선물 상세 조회
- 바코드 조회
- 바코드 사용 처리

## 확인 기준

- FE가 API 명세서만 보고 fetch 요청을 작성할 수 있어야 합니다.
- BE가 API 명세서 기준으로 JSON 응답을 구현할 수 있어야 합니다.
- DB 설계는 API에서 필요한 데이터를 기준으로 확정합니다.