# Backend Developer Portfolio

백엔드 개발자 포트폴리오입니다.  
Java/Spring 기반 웹 서비스 개발과 운영 경험을 바탕으로,  
실제 사용자 환경에서 발생하는 문제를 분석하고 해결하는 데 집중해 왔습니다.

---

## 👤 About Me

- 1년 차 백엔드 개발자
- Java / Spring 기반 웹 애플리케이션 개발 및 운영
- 로그, 권한, 필터링, 데이터 처리 흐름에 관심이 많음
- “왜 문제가 발생했는지”를 끝까지 추적하는 스타일

---

## 🛠 Tech Stack

### Backend
- Java 8 / 11 / 21  
- Spring Framework, Spring MVC  
- MyBatis  

### Database
- MySQL / MariaDB  

### Infra & Environment
- Linux (Rocky Linux)
- Tomcat 9 / 11
- Jenkins
- Git / GitHub

### Tools
- IntelliJ IDEA
- DBeaver
- Scouter
- Postman

---

## 💼 Work Experience

### 공공메일 SaaS 백엔드 개발 및 운영

- Java/Spring 기반 공공메일 SaaS 백엔드 개발
- 도메인(테넌트) 기반 인스턴스 분기 로직 유지보수
- 사용자/권한 관리 기능 개선
- 감사 로그(Audit Log) 필터링 및 예외 처리 로직 수정
- 운영 환경에서 발생한 장애 분석 및 패치 배포

**주요 경험**
- 페이징 처리된 조회 결과를 다운로드 로직과 분리해 오류 해결
- 필터 조건 조합에 따른 데이터 불일치 원인 분석
- 운영/개발 환경 차이로 인한 이슈 대응

---

## 🔧 Selected Fixes & Improvements

- **검색 결과 다운로드 오류 수정**
  - 페이징된 리스트와 전체 데이터 조회 로직 분리
  - 조회 조건 불일치로 인한 데이터 누락 문제 해결

- **계정 상태 필터링 오류 수정**
  - 복합 조건(정상/잠금/임시) 처리 로직 개선
  - 실제 사용자 검색 결과와 다운로드 결과 일치하도록 수정

- **감사 로그 필터 개선**
  - 특정 요청에 대해 로그 제외 조건 명확화
  - 환경별 동작 차이 원인 분석 후 공통 처리

---

## 📌 What I Care About

- 코드가 “왜 이렇게 작성됐는지” 설명 가능한 상태 유지
- 운영 환경에서 재현이 어려운 이슈를 로그와 흐름으로 추적
- 단순 기능 구현보다 **데이터 흐름의 일관성**

---

## 📂 Repository Structure

이 저장소는 다음 내용을 담고 있습니다.

- 실무에서 사용한 로직을 단순화한 예제
- 문제 상황 → 원인 → 해결 과정을 정리한 코드
- 백엔드 설계 및 데이터 처리 방식에 대한 개인 기록

---

## 📫 Contact

- GitHub: https://github.com/your-id
- Email: your-email@example.com

---
