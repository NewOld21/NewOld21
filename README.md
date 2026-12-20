<div align="center">
  <img src="./assets/system-header.svg" width="100%" alt="SeHeon Kim — Backend Engineering and AI Agents" />
</div>

<p align="center">
  <a href="https://velog.io/@shk0221/posts"><img src="https://img.shields.io/badge/Tech_Blog-14243A?style=for-the-badge&logo=velog&logoColor=7DE3CE" alt="Tech Blog" /></a>
  <a href="https://github.com/NewOld21"><img src="https://img.shields.io/badge/GitHub-14243A?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub" /></a>
  <a href="https://solved.ac/new01d"><img src="https://img.shields.io/badge/Solved.ac-14243A?style=for-the-badge&logoColor=white" alt="Solved.ac" /></a>
</p>

<div align="center">
  <b>안녕하세요, 개발자 김세헌입니다.</b>
  
  문제의 원인을 파악하고, 기술적 대안을 비교하며<br/>
  구현한 결과를 검증하는 개발을 추구합니다.
</div>

<br/>

## 💻 About Me

> **문제를 이해하고, 시스템을 설계하고, 결과를 검증합니다.**

백엔드 개발을 중심으로 분산 시스템의 데이터 정합성과 안정성을 고민합니다.  
최근에는 외부 API, LLM, 데이터베이스를 연결하는 AI Agent와 RAG 서비스를 개발하고 있습니다.

### How I Work

| Focus | How I Work |
| :--- | :--- |
| 🧩 **System Design** | 서비스 간 책임과 데이터 흐름을 정의하고, 기술 선택의 근거를 고민합니다. |
| 🔄 **Data Consistency** | 동시 요청과 분산 환경에서 데이터의 정합성을 유지하는 방법을 설계합니다. |
| ⚡ **Performance** | 부하 테스트와 응답 시간 측정을 통해 병목과 개선 효과를 확인합니다. |
| 🤖 **AI Agents** | 외부 Tool, 상태 관리, 계획 재수립을 활용해 사용자 요구를 처리합니다. |
| 🔍 **AI-assisted Development** | 요구사항 분석부터 설계·구현·검증까지 AI를 활용하되 결과를 직접 확인합니다. |

<br/>

## 🚀 Core Projects

<table>
  <tr>
    <td width="33%" align="center"><a href="https://github.com/ProfectProject/popcorn_msa"><img src="./assets/project-popcorn.svg" width="100%" alt="PopCorn — Distributed System, p95 953ms to 24ms" /></a></td>
    <td width="33%" align="center"><a href="https://github.com/BBZJUN/KCCI"><img src="./assets/project-jobdori.svg" width="100%" alt="Jobdori — AI Hackathon, 41 of 41 stages correctly extracted" /></a></td>
    <td width="33%" align="center"><a href="https://github.com/NewOld21/bagtrekking"><img src="./assets/project-bagtrekking.svg" width="100%" alt="bagtrekking — AI Agent, 5 scenarios" /></a></td>
  </tr>
  <tr>
    <td align="center"><b><a href="https://github.com/ProfectProject/popcorn_msa">PopCorn</a></b><br/><sub>예약·주문 MSA 플랫폼</sub></td>
    <td align="center"><b><a href="https://github.com/BBZJUN/KCCI">잡도리</a></b><br/><sub>AI 기반 채용 일정 관리 서비스<br/>🏆 대한상공회의소 해커톤 우수상</sub></td>
    <td align="center"><b><a href="https://github.com/NewOld21/bagtrekking">bag트레킹</a></b><br/><sub>등산 일정 AI Agent · 개인 개발</sub></td>
  </tr>
</table>

<details>
<summary><b>🍿 PopCorn — 분산 시스템 및 동시성 제어</b></summary>

- Redis Lua를 활용한 재고·예약 원자적 선점
- Kafka 기반 Saga, 보상 트랜잭션 및 Outbox + CDC 이벤트 발행
- CQRS 조회 모델 및 이벤트 멱등 처리
- 100 VUs 부하 테스트에서 p95 응답 시간 953ms → 24ms 개선

</details>

<details>
<summary><b>🏆 잡도리 — AI 정보 추출과 비교 검증</b></summary>

- 채용 공고 및 안내문에서 전형 일정 추출, 분류 및 캘린더 통합 관리
- Gemini API와 Structured Output 활용
- *자체 구성한 비정형 공고 10건의 전형 41개에서 규칙 기반 0개, AI 기반 41개 정확 추출(팀 실험 결과)*

</details>

<details>
<summary><b>🏔️ bag트레킹 — 외부 Tool 연계와 계획 재수립</b></summary>

- LangGraph 기반 AI Agent 및 FastAPI·Vue.js 서비스 1인 개발
- 산림청·기상청·지도 API 연계
- 사용자 조건, 기상·통제 정보에 따른 계획 생성 및 재수립
- 5개 시나리오 기반 동작 검증

</details>

<br/>

## 🧰 More Projects

| Project | What I Built |
| :--- | :--- |
| 🏠 **[Naisa](https://github.com/Naisa-space/naisa)** | 이사 준비 협업 플랫폼 · OAuth2 인증·인가, 프로젝트 관리, 견적 비교 및 AI 기능 확장 |
| 💍 **[MAIRRY](https://github.com/SSA-FARI/MAIRRY)** | AI 웨딩 금융 서비스 · 계약서와 웨딩 플랜 데이터 연계, 미지급 금액 집계 |
| 🌊 **[WaveFlow](https://github.com/Team-Honey-Badgers/RealWaveFlow)** | 음악 협업 플랫폼 · 파일 버전 관리 및 승인 워크플로 |
| 🖥️ **PintOS** | C 기반 OS 기능 구현 · Priority Donation, Alarm Clock, System Call, Lazy Loading |
| 📚 **CS-AS** | CS 학습 서비스 · RAG 기반 질의응답과 출처 인용, 퀴즈·채점 및 증분 인덱싱 |

<br/>

## 🎛️ Core Skillset

<div align="center">
  <img src="./assets/skill-keycaps.svg" width="100%" alt="Core skills: Java, Spring, Python, LangGraph, Redis, Kafka" />
</div>

<details>
<summary><b>전체 기술 스택</b></summary>

| Category | Stack |
| :--- | :--- |
| Languages | Java · Python · TypeScript · JavaScript · C |
| Backend | Spring Boot · Spring Security · FastAPI · NestJS · Node.js |
| AI | LangChain · LangGraph · Gemini · ChromaDB · RAG |
| Database & Messaging | PostgreSQL · MySQL · SQLite · Redis · Kafka · Debezium |
| Frontend | Vue.js · React · Next.js · Tailwind CSS |
| Infrastructure | Docker · Kubernetes · AWS · Linux |
| Test & Monitoring | k6 · Grafana · Prometheus |
| AI Development | Codex · Cursor |

</details>

<br/>

## 🏆 Awards & Experience

| Date | Achievement |
| :--- | :--- |
| 2026.12 | 🏆 **2026 청년 CAREER FAIR AI 해커톤 우수상** · 대한상공회의소 |
| 2023.08 | 국가우수장학금(이공계) · 한국장학재단 |

**Certifications** 
- 정보처리기사 
- SQLD

**Education**

- **SSAFY** · 삼성청년SW·AI아카데미 (2026.07 ~ Present)
- **KRAFTON Jungle** · 크래프톤 정글 8기 (2025.03 ~ 2025.07)

<br/>

## 🌱 Currently Exploring

| Area | Exploring |
| :--- | :--- |
| Distributed Systems | Event-driven architecture · Data consistency · Fault tolerance |
| AI Agent | Tool calling · State management · Replanning · Evaluation |
| RAG | Retrieval quality · Grounded responses |
| DevOps | Observability · Load testing · CI/CD |

<br/>

<details>
<summary><b>개발하면서 자주 던지는 질문</b></summary>

- 왜 이 기술이어야 하는가? 다른 대안과 비교했는가?
- 요청이 동시에 들어오거나 일부 서비스가 실패해도 데이터가 일관적인가?
- AI의 도구 호출 결과와 응답을 어떻게 검증할 수 있는가?
- 팀원이 이해하고 유지보수할 수 있는 구조인가?
- 개선의 효과를 테스트나 데이터로 확인했는가?

</details>

<br/>

## 📈 Activity

<div align="center">
  <a href="https://solved.ac/new01d">
    <img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=new01d" alt="Solved.ac profile"/>
  </a>
  <br/>
  <a href="https://github.com/NewOld21">GitHub contributions & repositories</a>
</div>

<br/>

<div align="center">

### Understand. Design. Verify.

문제를 그냥 넘기지 않고,<br/>
더 안정적이고 이해하기 쉬운 시스템을 만들어갑니다.

</div>
