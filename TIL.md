Today I Learned

# 20230421

## YOUTUBE API

### 초기 세팅

1. Google Cloud Platform 가입
2. 콘솔로 이동
3. 프로젝트 생성 또는 선택
4. 대시보드로 이동
5. 라이브러리 선택 (youtube data api v3)
6. OAuth 동의화면 생성
   1. 앱 이름, 사용자 지원 이메일, 개발자 이메일 필수
   2. 앱 이름에 WONTUBE가 불가능했다. 아마 YOUTUBE랑 유사해서 그런듯
7. 사용자 인증 정보 만들기
   1. API KEY 생성

## Google Auth

1. Google Cloud Platform
2. 콘솔로 이동
3. 프로젝트 선택
4. 사용자 인증 정보 만들기
5. OAuth 클라이언트 ID 만들기
   1. 애플리케이션 유형 선택
   2. 이름 작성
   3. 승인된 자바스크립트 원본 uri 주소 추가 (http://localhost:5173)
   4. 만들기
6. react-oauth/google 설치
   1. https://github.com/MomenSherif/react-oauth

## dotenv

api key 등 숨겨야할 값들을 위한 dotenv

- vite는 dotenv 라이브러리가 필요하지 않다.
- prefix로 `VITE_`를 추가해야 한다.
- https://vitejs-kr.github.io/guide/env-and-mode.html
