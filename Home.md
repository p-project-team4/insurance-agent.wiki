# insurance-agent 위키

보험사기 조사 담당자의 자연어 질문을 검증된 DB 조회로 답하고, 답할 수 없거나 막아야 하는 질문은 되묻기(CLARIFY)·보류(ABSTAIN)·차단(BLOCK)으로 끝내는 AI 조사 지원 도구입니다. 전부 Python으로 구현합니다.

## 팀과 역할

| 이름 | 담당 |
| --- | --- |
| 홍승수 | 에이전트·백엔드 (LangGraph 분기·재해석, FastAPI, 모듈 통합) |
| 박현서 | 질의 해석·시맨틱 레이어 |
| 김준혁 | 데이터·쿼리 엔진 (DB, NL2SQL) |
| 서관우 | 조사 시나리오·UI·평가 데이터셋 |
| 이다영 | 검증·성능 평가 |

## 저장소 구조 (12/13 `develop` 기준)

| 경로 | 내용 |
| --- | --- |
| `frontend/` | Streamlit 조사 워크벤치. 고정 헤더, 질의 및 조회 원장(질문당 카드 하나), 필요할 때 여는 근거 패널(근거 검증·회신 초안·조회 이력) |
| `backend/` | FastAPI `POST /query` + LangGraph 그래프 (차단 → 범위 → 모호성 → 해석 → Judge → 엔진 → 결과 검증, 재해석 최대 2회) |
| `semantic_layer/` | 질문을 보험 업무용 Logical Catalog로 해석해 공용 Query IR 생성 (Mock·Claude 해석기) |
| `agent/` | `nl2sql_core`: 모의DB 전처리·적재, Query IR → SQL 컴파일러, 실행 전 검사, 읽기 전용 실행기. PostgreSQL 16 (Docker) |
| `common/` | 공용 계약 패키지 `insurance_common`: 상태·사유 코드, Query IR, 엔진 결과 형식 |
| `evaluation/` | 평가 하네스 `eval_harness`: 평가 질문 30개, 평가용 DB, 채점·지표, B0·B1·B2 실행 |

## 현재 상태 (12/13 기준)

열린 PR은 없습니다. 12/13에 마지막으로 머지된 작업은 다음과 같습니다.

| PR | 내용 |
| --- | --- |
| #65 | 평가 B0 베이스라인 (Claude가 테이블 정의만 보고 SQL 작성) |
| #84 | Judge 판정 뒤에 코드 규칙 적용 (맞는 기간 기준을 막는 문제, 근거 없는 group_by) |
| #86 | 조사 워크벤치 편의성 개편 (고정 헤더, 여닫는 근거 패널, 지난 카드 접기) |

B0/B1/B2 비교 결과(12/9, 270회): 정답률 B0 4.4% · B1 95.6% · B2 93.3%, 오답 6 · 2 · 0건. 자세한 내용은 [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) 6절과 [최종 성능 검증 결과](https://github.com/p-project-team4/insurance-agent/wiki/%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EA%B2%80%EC%A6%9D-%EA%B2%B0%EA%B3%BC)를 보세요.

시연용 요청 대상자는 평가용 DB 사례 1번 **`9000101`**입니다 (프론트 사이드바 기본값).

## 문서

| 문서 | 위치 |
| --- | --- |
| [[개발 환경 세팅]] · [[Git 규칙]] · [[아키텍처]] · [[API 명세]] | 위키 |
| 모듈별 기술 문서 ([Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) · [Semantic Layer](https://github.com/p-project-team4/insurance-agent/wiki/Semantic-Layer) · [Data & NL2SQL](https://github.com/p-project-team4/insurance-agent/wiki/Data-%26-NL2SQL) · [LLM Judge](https://github.com/p-project-team4/insurance-agent/wiki/LLM-Judge) · [Frontend & UX](https://github.com/p-project-team4/insurance-agent/wiki/Frontend-%26-UX)) | 위키 |
| 처리 상태 판정 기준·사유 코드 | [`docs/status-criteria.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/status-criteria.md) |
| ERD · 전처리 설명 | [`docs/erd.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/erd.md) · [`docs/preprocessing.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/preprocessing.md) |
| 시맨틱 레이어 연동 · Logical Catalog | [`docs/integration/semantic-layer.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/integration/semantic-layer.md) · [`docs/semantic-layer/logical-catalog.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/semantic-layer/logical-catalog.md) |
| 미결 질의(재질문 이어가기) 처리 | [`docs/integration/pending-clarification.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/integration/pending-clarification.md) |
| 실험 기록 | [`docs/experiments/`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/experiments) |
| 모듈 README | [backend](https://github.com/p-project-team4/insurance-agent/blob/develop/backend/README.md) · [agent](https://github.com/p-project-team4/insurance-agent/blob/develop/agent/README.md) · [semantic_layer](https://github.com/p-project-team4/insurance-agent/blob/develop/semantic_layer/README.md) · [common](https://github.com/p-project-team4/insurance-agent/blob/develop/common/README.md) · [evaluation](https://github.com/p-project-team4/insurance-agent/blob/develop/evaluation/README.md) · [frontend](https://github.com/p-project-team4/insurance-agent/blob/develop/frontend/README.md) |
| 회의록 | 사이드바의 Notion 링크 |
