<div align="center">
  <img src="assets/profile-banner.png" alt="Park Seohyeon · AI Agent & Software Engineering" width="100%" />

  # 안녕하세요, 박서현입니다!

  **AI Agent Engineer · Backend & Integration · Team Lead**

  사용자 판단과 AI의 실행을 연결하고, 안정적으로 동작하는 서비스를 개발합니다.<br/>
  LangGraph 기반 멀티 에이전트 설계부터 비동기 워크플로, 장애 복구 및 통합 검증까지 경험했습니다.

  <a href="https://github.com/parksh4622-cell/fridge-planner#readme"><img src="https://img.shields.io/badge/Portfolio-ONE--EAT-E94C3F?style=for-the-badge" alt="원잇 포트폴리오" /></a>
  <a href="https://github.com/parksh4622-cell/fridge-planner#engineering-highlights"><img src="https://img.shields.io/badge/Engineering-Highlights-2F6255?style=for-the-badge" alt="핵심 기술 기여" /></a>
  <a href="https://github.com/parksh4622-cell/fridge-planner/tree/main/docs/portfolio"><img src="https://img.shields.io/badge/GitHub-Contributions-24292F?style=for-the-badge&logo=github" alt="개발 기여 기록" /></a>
</div>

## Engineering at a glance

**LG전자 AX School · 1팀 1호선 팀장 / R2**로 6인 팀의 Vision AI 서비스 원잇을 개발했습니다. 감독 에이전트, 그래프 A–D, Celery 작업 실행 흐름과 통합 테스트를 담당했습니다.

<div align="center">

| **78** | **160** | **245** | **4** |
| :---: | :---: | :---: | :---: |
| 직접 작성 PR | 리뷰 참여 PR | 제출 리뷰 | 담당 그래프 A–D |

</div>

<sub>2026-12-22 UTC 기준 원본 팀 공개 GitHub 기록. [기여 기록 원문](https://github.com/parksh4622-cell/fridge-planner/tree/main/docs/portfolio)</sub>

## What I built

| **Agent Orchestration** | **Reliable Workflow** |
| :--- | :--- |
| LangGraph 상태 그래프 A–D 구현, 감독·계획 AI의 허용 분기와 검증 Tool 연결 | `interrupt()`와 `Command(resume=...)` 기반 사용자 응답 대기·재개, MySQL 체크포인트와 Celery 실행 연계 |
| [감독 AI 구현 PR #334](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/334) | [작업 복구 PR #236](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/236) |
| **AI Evaluation** | **Product Improvement** |
| 고정 시험셋에서 LLM 오판을 재현하고 Python 계산값을 제공해 판단 품질 개선 | 앱에서 발견한 추천 순서와 식후 기록 문제를 상태·정렬 로직 변경 및 회귀시험으로 해결 |
| [모델 평가·개선 PR #359](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/359) | [추천 개선 PR #475](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/475) · [식후 흐름 PR #458](https://github.com/lgaxschool-main-project-team1/fridge-planner/pull/458) |

## Engineering impact

| 정상 응답 재개 | 재전송 중복 기록 | 감독 AI 오판 개선 |
| :---: | :---: | :---: |
| **4/4건** | **0/3건** | **2/3 → 0/3건** |
| 임시 MySQL 시험 | 임시 MySQL 시험 | A3 T11 실제 모델 호출 |

부모가 AI의 질문에 답하는 동안 Worker가 계속 실행되지 않도록 설계했습니다. 장애가 발생하면 작업 원장과 체크포인트를 비교해 같은 질문에서만 응답을 재개하도록 구현했습니다. 감독 AI의 오판은 고정 시험셋에서 재현하고 개선 효과를 확인했습니다.

<sub>개발·시험 환경에서 측정한 결과입니다. [실행 흐름, 코드 및 검증 근거](https://github.com/parksh4622-cell/fridge-planner#03-engineering-case-studies)</sub>

## Featured project

### [ONE-EAT · 원잇](https://github.com/parksh4622-cell/fridge-planner#readme)

<a href="https://github.com/parksh4622-cell/fridge-planner#readme">
  <img src="https://raw.githubusercontent.com/parksh4622-cell/fridge-planner/main/docs/portfolio/cover.png" alt="원잇 Vision AI 가족 저녁 서비스" width="100%" />
</a>

**냉장고부터 식탁까지 가족의 저녁을 돕는 Vision AI 서비스**

냉장고 사진·영상 재고 인식, 급식·가족 조건 기반 맞춤 추천, 아이 몫 조리, 주간 식품군 균형 및 채소 한 입 도전을 하나의 서비스로 연결했습니다.

| 담당한 기술 | 핵심 설계 |
| --- | --- |
| Agent flow | 저녁 계획 A · 식후 기록 B · 급식 등록 C · 월간 리포트 D |
| Human-in-the-loop | 사용자 질문, 상태 저장, 부모 승인 후 재개, 응답 검증 |
| Agent reliability | 재촬영 한도, 규칙 기반 대체 흐름, 안전한 Worker 복구 |
| Integration & quality | AWS 격리 앱 통합 검증, 예외·회귀시험, 코드 리뷰 |

[프로젝트 상세](https://github.com/parksh4622-cell/fridge-planner#readme) · [AI Agent 설계서](https://github.com/parksh4622-cell/fridge-planner/blob/main/docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md) · [구현 코드](https://github.com/parksh4622-cell/fridge-planner/tree/main/backend/app/graphs) · [테스트 코드](https://github.com/parksh4622-cell/fridge-planner/tree/main/backend/tests/graphs)

## Tech stack

### Core Engineering

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

### Service Integration & Project Experience

| 영역 | Technologies |
| --- | --- |
| **AI & Vision** | ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white) ![Vision AI](https://img.shields.io/badge/Vision%20AI-3D6D60?style=flat-square) |
| **API & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat-square) |
| **App & Infrastructure** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Web Study** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white) |

## Other project

### [React & Vite Study](https://github.com/parksh4622-cell/GitTestCloudReact)

React 19와 Vite 환경에서 컴포넌트 구성 및 `useState`를 실습한 프런트엔드 학습 프로젝트입니다.

## How I work

| **Design** | **Implement** | **Validate** |
| --- | --- | --- |
| 고객의 문제와 예외 상황을 분석하고 상태·API 계약을 정의합니다. | 에이전트와 Tool을 연결하고 검증 가능한 규칙을 구현합니다. | 코드 리뷰, 회귀시험, 실기기 확인으로 품질을 높입니다. |

AI 에이전트의 신뢰성과 백엔드 아키텍처, 사용자 경험을 연결하는 개발에 관심이 있습니다.

<div align="center">
  <a href="https://github.com/parksh4622-cell/fridge-planner#engineering-highlights"><img src="https://img.shields.io/badge/View-Engineering%20Portfolio-2F6255?style=for-the-badge" alt="개발 포트폴리오 보기" /></a>
  <a href="https://github.com/parksh4622-cell?tab=repositories"><img src="https://img.shields.io/badge/Explore%20Repositories-24292F?style=for-the-badge&logo=github" alt="공개 저장소 둘러보기" /></a>
</div>
