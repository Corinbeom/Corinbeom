## About
문제를 먼저 정의하고, 필요한 기술을 빠르게 붙여 끝까지 완성하는 개발자입니다.
기능들을 한 시스템으로 묶어 사용자 여정을 만들고, 성능과 운영 복잡도를 함께 줄이는 설계를 선호합니다.

## Projects

지금 운영 중인 서비스는 **Read On Me**, **KnowYourCode**, **Blue Hour** 세 개입니다. 표의 서비스 링크에서 바로 써 볼 수 있습니다.

| 프로젝트 | 한 줄 소개 | 기술 | 링크 |
| --- | --- | --- | --- |
| **Read On Me** | 내 서재에서 오늘 읽을 책을 골라 주는 AI 사서 | Spring Boot · FastAPI · pgvector · Expo | [서비스](https://read-on-me-beta.pages.dev) · [코드](https://github.com/Corinbeom/READ-ON-ME) |
| **KnowYourCode** | 내 저장소·커밋으로 질문을 만들어 코드 이해도를 확인하는 서비스 | Next.js · FastAPI · Redis | [서비스](https://knowyourcode.cloud) · [코드](https://github.com/Corinbeom/Knowyourcode) |
| **Blue Hour** | 이력서로 면접 질문을 만들고 답변에 피드백을 주는 취업 준비 서비스 | Spring Boot · Next.js · PostgreSQL | [서비스](https://bluehour.my) · [코드](https://github.com/Corinbeom/BlueHour) |
| **SingSongGame** | 방에 모여 노래를 맞히는 실시간 멀티플레이 게임 (팀) | Spring Boot · STOMP · Next.js | [코드](https://github.com/orgs/DRS-SingSongGame/repositories) |
| **KorPlace** | 공공데이터 문화행사·관광 정보 통합 조회 서비스 (팀) | Spring Boot · React · MySQL | [코드](https://github.com/orgs/MatsuriSeoul/repositories) |

### Read On Me
- 공개 베타 모바일 웹. 웹(Cloudflare Pages)과 API·AI 서버(OCI)를 나눠 배포
- 추천 요청은 Spring이 작업으로 저장한 뒤 정해진 수만큼만 AI 서버로 넘기고, 앱은 상태를 확인해 결과를 받음
- 사람이 검수한 추천 코퍼스를 고정 질문 평가를 통과한 묶음만 교체해 반영
- PR·`main` 푸시마다 테스트 후 이미지 배포, 서버 반영을 확인한 뒤 웹 배포

### KnowYourCode
- 저장소 모드와 커밋 모드. 커밋 diff를 변경 덩어리별 근거로 나누고, 로직이 바뀐 근거로 질문 생성
- 생성된 질문의 경로·코드 조각을 원본과 대조하고, 겹치거나 맞지 않으면 다시 생성
- 비공개 저장소 동의, 비밀값 마스킹, Redis 기반 사용자·IP별 일일 한도

### Blue Hour
- 이력서 기반 면접 질문, 스피치 면접, 공고 매칭, CS 퀴즈, 지원 현황 관리
- 헥사고날 구조의 Spring Boot API. AI 공급자를 기능별로 골라 연결
- 답변 피드백을 트랜잭션 커밋 이후 비동기로 생성하고, 오래 걸린 건은 실패로 정리

### SingSongGame
- 크래프톤 정글 8기 팀 프로젝트
- 게임 흐름 조율과 상태 관리를 나누고 판정·점수·라운드 예약을 별도 클래스로 분리
- 연결이 끊겼을 때 같은 게임 채널로 다시 접속하는 재연결 흐름
- 세 서비스(Next.js·Spring·FastAPI)를 각각 이미지로 만들어 EC2에 배포하는 워크플로

### KorPlace
- 서울시·경기도·관광공사 등 기관별로 다른 공공데이터 응답 구조를 표준화해 검색 조건을 하나로 통일

## Tech
### Backend
![Java](https://img.shields.io/badge/Java-000000?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-000000?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-000000?style=for-the-badge&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-000000?style=for-the-badge&logo=hibernate&logoColor=white)
![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-000000?style=for-the-badge&logo=fastapi&logoColor=white)

### Frontend
![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-000000?style=for-the-badge&logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000000?style=for-the-badge&logo=expo&logoColor=white)

### Data
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000000?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-000000?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-000000?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-000000?style=for-the-badge&logo=redis&logoColor=white)

### Infra
![Docker](https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=white)

## Links
- Blog: [Velog](https://velog.io/@corinbeom/posts)
- Email: eun4005@gmail.com
