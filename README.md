# 안녕하세요, 정상훈입니다 👋

Java와 Spring 기반으로 백엔드 개발을 하고 있습니다.  
실시간 데이터 처리와 AI 기능을 서비스에 연동하는 작업을 해 왔습니다.

📫 1230david@naver.com

## 🛠 Tech Stack

<table>
  <tr>
    <td><b>Language</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
      <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA"/>
    </td>
  </tr>
  <tr>
    <td><b>Database</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
    </td>
  </tr>
  <tr>
    <td><b>Migration</b></td>
    <td>
      <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway"/>
    </td>
  </tr>
  <tr>
    <td><b>CI/CD</b></td>
    <td>
      <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins"/>
    </td>
  </tr>
  <tr>
    <td><b>AI</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/>
    </td>
  </tr>
</table>

## 🚀 Featured Projects

### Penguin Milk · 뉴스 기반 모의투자 학습 서비스
<!-- TODO: 저장소 이전 후 제목에 링크 추가 -->
팀장 · 6인 · SSAFY · 2026

- 60초 주기 시세 조회를 증권사 실시간 구독으로 바꿔 체결마다 화면에 반영
- 시세 데이터는 WebSocket, 자산 평가액은 SSE로 분리해 데이터 특성에 맞게 실시간 통신 방식 적용
- 부하 테스트로 같은 초 체결이 누락되던 결함을 찾아 갱신 기준 수정

`Java` `Spring Boot` `WebSocket` `SSE` `PostgreSQL`

### [SeCoMe](https://github.com/jeongsanghoedam/secome) · 문서 기반 협업 AI 영상회의 서비스
팀장 · 6인 · SSAFY · 2026

- 최대 2분 걸리던 AI 개정안 생성을 요청과 분리하고 작업 상태를 저장 (동시 처리 5건 제한)
- 동시 수정에 낙관적 락 적용, Jenkins로 dev / prod 배포 분리

`Java` `Spring Boot` `JPA` `PostgreSQL` `Jenkins`

### [꾸기](https://github.com/TeamYumYum) · 사진으로 식단을 기록하는 AI 건강 코치 앱
팀원 (AI · Backend 담당) · 6인 · SSAFY · 2026

- 인용 대조와 숫자 재계산으로 근거 없는 답변을 차단하는 RAG 영양 상담 채팅 구현
- 음식 인식은 AI, 영양 수치는 공식 데이터와 서버 계산이 맡도록 역할 분리

`Python` `FastAPI` `Spring Boot` `RAG` `LLM API`

## 📁 Other Projects

| 프로젝트 | 내용 |
| --- | --- |
| **세금 계산 챗봇**<br/><sub>산학협력 · 팀원 · 2025</sub> | 세법 질문은 RAG, 세액은 정해진 산식으로 처리하도록 분리해 정확도 60% → 85% |
| **[두리번](https://github.com/duribeon-ssafy-home/ssafy-home)**<br/><sub>SSAFY · 팀원 · 2026</sub> | 부동산 매물 위험도 분석 API 담당. 비교 매물이 3건 이하면 점수 대신 '측정 불가' 반환 |
| **수어 번역 키오스크**<br/><sub>캡스톤디자인 · PM · 2025</sub> | CNN·RNN·LSTM·GRU 비교 후 가벼운 GRU를 튜닝해 연속 수어 인식. 논문 2편 · 팀워크상 |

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
