# 안녕하세요, 정상훈입니다 👋

Java·Spring 기반 백엔드 개발자입니다.  
실시간 데이터 처리와, 서비스에 AI 기능을 연동하는 작업을 주로 해 왔습니다.

📫 1230david@naver.com

## 🛠 Tech Stack

**Language**  
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**Backend**  
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)

**Database**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)

**CI/CD**  
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)

**AI**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

## 🚀 Featured Projects

### Penguin Milk · 뉴스 기반 모의투자 학습 서비스
<!-- TODO: 저장소 이전 후 제목에 링크 추가 -->
팀장 · 6인 · SSAFY · 2026

- 60초 주기 시세 조회를 증권사 실시간 구독으로 바꿔 체결마다 화면에 반영
- 구독 전환이 필요한 시세는 WebSocket, 받기만 하는 자산 평가액은 SSE로 분리
- 부하 테스트로 같은 초 체결이 누락되던 결함을 찾아 갱신 기준 수정

`Java` `Spring Boot` `WebSocket` `SSE` `PostgreSQL`

### [SeCoMe](https://github.com/jeongsanghoedam/secome) · 문서 기반 협업 AI 영상회의 서비스
팀장 · 6인 · SSAFY · 2026

- 최대 2분 걸리던 AI 개정안 생성을 요청과 분리하고 작업 상태를 저장 (동시 처리 5건 제한)
- 프로젝트 도메인 API 구현, 동시 수정에 낙관적 락 적용
- MySQL에서 PostgreSQL로 전환, Jenkins로 dev / prod 배포 분리

`Java` `Spring Boot` `JPA` `PostgreSQL` `Jenkins`

### [꾸기](https://github.com/TeamYumYum) · 사진으로 식단을 기록하는 AI 건강 코치 앱
팀원 (AI 담당) · 6인 · SSAFY · 2026

- 인용 대조와 숫자 재계산으로 근거 없는 답변을 차단하는 RAG 영양 상담 채팅 구현
- 음식 인식은 AI, 영양 수치는 공식 데이터와 서버 계산이 맡도록 역할 분리
- 설정 하나로 여러 LLM 공급자를 전환하는 게이트웨이 구현

`Python` `FastAPI` `RAG` `LLM API`

## 📁 Other Projects

- **세금 계산 챗봇** · 세금 솔루션 기업 산학협력 · 팀원 · 2025  
  세법 질문은 RAG, 세액은 정해진 산식으로 처리하도록 분리해 같은 테스트셋에서 정확도 60% → 85%
- **[두리번](https://github.com/duribeon-ssafy-home/ssafy-home)** · 부동산 매물 위험도 분석·추천 서비스 · 팀원 · 2026  
  위험도 분석 API 담당. 비교 매물이 3건 이하면 점수 대신 '측정 불가'를 반환
- **수어 번역 키오스크** · 캡스톤디자인 · PM · 2025  
  CNN·RNN·LSTM·GRU 비교 후, LSTM보다 가벼운 GRU를 튜닝해 연속 수어 인식 성능 확보. 학회 논문 2편 · 팀워크상

## 🔧 In Progress

- **코어뱅킹 원장 시스템** · C로 은행 원장 시스템을 구현하는 팀 프로젝트 (~2027.01)

## 🎓 Education & Certifications

**Education**
- 삼성 청년 SW·AI 아카데미(SSAFY) 15기 · 2026.01 ~ 2026.12
- 부경대학교 컴퓨터인공지능공학부 졸업 · 2026.02
- LG Aimers AI 교육과정 · 2024.07 ~ 2024.08
- AI Summer School, Hangzhou Dianzi University (다국적 팀 프로젝트) · 2023.08

**Certifications** &nbsp; 정보처리기사 · 빅데이터분석기사 · SQLD · ADsP  
**Language** &nbsp; TOEIC 945 · OPIc IH

## 🏆 Awards & Publications

- SSAFY AI Challenge 부·울·경 캠퍼스 3위 · 2026.05
- DevDay 캡스톤디자인 경진대회 팀워크상 · 2025.12
- 「실시간 한국수어 번역 시스템 구현」 · 한국인터넷정보학회 추계학술발표대회 · 2025
- 「수어 인식을 위한 CNN, RNN 모델 성능 비교」 · 대한임베디드공학회 ICT 대학생 논문경진대회 · 2025.06
- 자료분석학회 하계 학술발표대회 포스터 발표 (세금 계산 챗봇) · 2025
