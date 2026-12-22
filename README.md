<div align="center">
  <img src="assets/profile-banner.png" alt="Park Seohyeon · AI Agent & Software Engineering" width="100%" />

  # 안녕하세요, 박서현입니다!

  **AI 에이전트 개발 · 백엔드 · 서비스 통합 검증**

  사용자 문제를 이해하고, AI 기술을 실제로 사용할 수 있는 서비스로 구현하는 데 관심이 있습니다.<br/>
  새로운 기술을 배우고 직접 실험하며, 끝까지 동작을 확인하는 개발자가 되고 싶습니다.

  <a href="https://github.com/parksh4622-cell/fridge-planner"><img src="https://img.shields.io/badge/Featured%20Project-ONE--EAT-E94C3F?style=for-the-badge" alt="ONE-EAT 프로젝트" /></a>
  <a href="https://github.com/parksh4622-cell/fridge-planner/tree/main/docs/portfolio"><img src="https://img.shields.io/badge/Engineering-Contribution%20Archive-2F6255?style=for-the-badge" alt="개발 기여 기록" /></a>
</div>

## About me

- LG전자 AX School 실전 프로젝트 **1팀 1호선 팀장 · R2**로 원잇을 개발했습니다.
- LangGraph 기반 감독 에이전트, 업무별 상태 그래프, 사용자 응답에 따른 작업 중단·재개를 구현했습니다.
- 기능 구현에서 멈추지 않고 API·Worker·모바일 앱의 연결, 예외 처리와 실제 사용자 흐름을 검증했습니다.
- 팀원들과 설계 기준을 논의하고 코드 리뷰, 테스트, 재검증을 통해 서비스를 개선했습니다.

## Tech stack

프로젝트에서 사용하거나 실습한 기술입니다.

| 영역 | Technologies |
| --- | --- |
| **AI & Agent** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Vision AI](https://img.shields.io/badge/Vision%20AI-3D6D60?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white) |
| **Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat-square) |
| **App & Web** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white) |
| **Infrastructure & Quality** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |

## Featured projects

### [ONE-EAT · 원잇](https://github.com/parksh4622-cell/fridge-planner)

<a href="https://github.com/parksh4622-cell/fridge-planner">
  <img src="https://raw.githubusercontent.com/parksh4622-cell/fridge-planner/main/docs/portfolio/cover.png" alt="원잇 Vision AI 가족 저녁 서비스" width="100%" />
</a>

**냉장고부터 식탁까지 가족의 저녁을 돕는 Vision AI 서비스**

LG전자 AX School 팀 프로젝트에서 감독 에이전트와 상태 그래프 A~D, 비동기 실행 흐름 및 통합 테스트를 담당했습니다. Vision 인식, 규칙 기반 검증, Human-in-the-loop를 연결해 부모의 확인과 승인 이후 작업을 안전하게 재개하도록 구현했습니다.

| 직접 작성한 이슈 | 직접 작성한 PR | 리뷰 참여 PR | 제출한 리뷰 |
| :---: | :---: | :---: | :---: |
| **21** | **78** | **160** | **245** |

[프로젝트 상세](https://github.com/parksh4622-cell/fridge-planner) · [Agent 설계서](https://github.com/parksh4622-cell/fridge-planner/blob/main/docs/deliverables/AI_Agent_%EC%84%A4%EA%B3%84%EC%84%9C.md) · [원본 기여 기록](https://github.com/parksh4622-cell/fridge-planner/tree/main/docs/portfolio)

<details>
<summary><b>개발 과정과 검증 결과 더 보기</b></summary>

- 부모 응답 후 정상 재개 4/4건 및 Worker 재개 후 완료 4/4건 확인 (임시 MySQL 시험)
- 재전송에 따른 중복 기록 0/3건 확인 (임시 MySQL 시험)
- AWS 격리 및 운영 앱에서 재료 인식, 추천, 부모 승인, 식후 기록을 연결해 검증
- 리뷰별 승인·수정 요청, 작성일과 원본문서 링크를 개인 저장소에 보존

기여 수치와 검증 범위는 원본 팀 공개 기록을 바탕으로 정리했습니다.

</details>

### [React & Vite Study](https://github.com/parksh4622-cell/GitTestCloudReact)

React 19와 Vite 개발 환경, 컴포넌트 구성과 `useState`를 실습한 프런트엔드 학습 프로젝트입니다.

`React` · `JavaScript` · `Vite` · `CSS`

## How I work

| 설계 | 구현 | 검증 |
| --- | --- | --- |
| 사용자 흐름과 예외 상황을 분석하고 상태·API 계약을 정의합니다. | 에이전트 실행과 데이터 흐름을 연결하고 재현 가능한 규칙을 적용합니다. | 코드 리뷰, 회귀시험, 실기기 확인으로 문제를 찾고 개선합니다. |

관심 분야는 **AI 에이전트의 신뢰성, Vision AI 서비스, 백엔드 아키텍처와 사용자 경험을 연결하는 개발**입니다.

<div align="center">
  <a href="https://github.com/parksh4622-cell?tab=repositories"><img src="https://img.shields.io/badge/Explore%20Repositories-24292F?style=for-the-badge&logo=github&logoColor=white" alt="공개 저장소 둘러보기" /></a>
</div>
