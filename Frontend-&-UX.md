# Frontend & UX

**담당자** 서관우 · 코드 `frontend/` · 기준 develop + PR #86(리뷰 중)

## 1. 모듈 개요 및 역할

`frontend/`는 보험사 SIU 조사 담당자가 쓰는 **Streamlit 조사 워크벤치**입니다. 자연어 질문을 백엔드 `POST /query`로 보내고, 돌아온 응답을 질문 하나당 카드 하나로 보여 줍니다.

- **결과 표시:** 답변 문장, 결과 표, 차트, 타임라인·연결 표, 표 아래 Note(적용 기준·조회 범위·반환 행 수)
- **근거 확인:** 백엔드가 어떻게 해석했고 무엇을 검증했는지(Query IR, 해석 규칙, 조회 범위, 검증 항목, SQL)를 근거 패널에서 보여 줍니다.
- **멈춘 이유 안내:** CLARIFY·BLOCK·ABSTAIN이면 사유 코드와 멈춘 단계를 보여 줍니다.
- **회신 보고서 초안:** 조사 담당자가 고른 응답만 모아 보험사 회신용 초안(.md)을 만듭니다.

시스템의 핵심은 "LLM이 SQL을 직접 쓰지 않고, 검증을 통과한 결과만 내보낸다"는 신뢰성입니다. UI는 이 신뢰성을 조사 담당자가 직접 확인하는 창구입니다. **보험사기 여부나 지급 여부는 판단하지 않습니다.**

조사 시나리오 S1~S6(청구 흐름, 반복 사고·역할 교차, 가입 직후 사고, 동반 청구, 피해자·지급 규모, 받으면 안 되는 요청)은 사이드바 "자주 쓰는 조회"와 mock 응답, 다음 질문 추천의 기준이 됩니다. 평가셋(183문항)은 모의 DB 정보가 들어 있어 레포가 아닌 팀 시트에서 관리합니다.

## 2. 설계 배경 및 기술적 의사결정

원칙은 **"화면이 백엔드보다 더 확신하지 않는다"**입니다. 응답에 근거가 있는 것만 보여 주고, 없으면 단정하지 않습니다.

| 결정 | 이유 | 구현 |
| --- | --- | --- |
| Streamlit (1.50 이상) | 계획서 후보는 React/Vite였지만,  시연 가능한 화면을 만들고 팀 전원이 파이썬으로 함께 고칠 수 있는 쪽을 택함 | `requirements.txt`에 `streamlit>=1.50` |
| 응답 형식 먼저 제안, mock 우선 개발 | 백엔드보다 먼저 화면을 만들어 요청·응답 형식을 맞춤 | 프로토타입(#4)에서 제안한 형식이 백엔드 `/query` API(#10)로 채택됨 |
| 새 API를 요구하지 않음 | 모듈 간 결합을 줄이고 통합 비용을 낮춤 | 타임라인·연결 표·Note는 응답에 이미 있는 `query_ir`와 표 열만으로 판단  |
| 근거가 있을 때만 "통과" | 근거 없이 통과라고 하면 신뢰성 과장 | 근거가 없으면 "통과(추정)", 모르는 사유 코드는 "확인 불가" |
| NULL과 0 구분 (#49) | 값이 없는 칸을 0원으로 보이면 잘못된 결론 | NULL은 "-", 0은 0. NULL만으로 "기록 없음"이라 단정하지 않음 |
| 차단 질문 원문 비노출 | 차단된 질문에 식별정보가 있을 수 있음 | 카드·근거·이력·보고서에 "차단된 요청 (질문 원문 비노출)", 보고서에서 SQL 제외 |
| 응답 글자를 HTML로 해석하지 않음 | 질문·사유·조회 범위 값이 화면 HTML에 들어감 | `theme.py`에서 모두 `html.escape` |
| 다음 질문은 규칙 기반 | LLM을 쓰면 토큰 비용이 들고 결과가 매번 달라짐 | 시나리오 순서 규칙으로 최대 2개 추천 (`next_questions.py`) |
| mock에 모의 DB 정보를 넣지 않음 | 모의 DB와 매뉴얼은 외부 유출 금지 | 코드값·실제 컬럼명·데이터 기간 대신 지어낸 값 |

**화면 구조 변경 (#76 → #85):** 채팅 말풍선은 질문과 결과가 떨어져 있어 어느 질문의 결과인지 헷갈렸습니다. 그래서 질문 하나당 카드 하나로 바꿨습니다(#77). 이후 팀 피드백(근거 패널 때문에 가운데가 좁음, 스크롤하면 헤더까지 밀림)을 반영해 Claude 앱과 같은 구조로 바꿨습니다(#86).
- **고정 헤더**
- **가운데 카드**
- **오른쪽 근거 패널:** 열고 닫을 수 있음. 열면 가운데를 밀어내고, 닫으면 카드가 전체 폭을 씀

## 3. 아키텍처 및 처리 흐름

```mermaid
flowchart LR
    U["조사 담당자"] -->|"질문 · 예시 · 추천 · 선택지 버튼"| A["app.py<br/>화면 조립"]
    A --> C["client.ask()<br/>대상자 공백 제거"]
    C -->|"API_URL 있음"| B["POST /query<br/>백엔드"]
    C -->|"API_URL 없음"| M["mock_data<br/>시나리오 39문항"]
    B --> N["normalize()<br/>응답 형식 맞춤 · 오류 → ERROR"]
    M --> N
    N --> K["상태별 카드<br/>ANSWER · CLARIFY · BLOCK · ABSTAIN · ERROR"]
    K --> E["근거 패널<br/>근거 검증 · 회신 초안 · 조회 이력"]
    K --> R["회신 보고서 초안<br/>담은 응답만"]
```

1. 조사 담당자가 입력창이나 사이드바 예시, 다음 질문 추천, 재질문 선택지 버튼으로 질문합니다. 대상자가 숫자 가명 ID 형식이 아니면 입력이 막힙니다.
2. `client.ask()`가 `session_id`, `question`, `target`을 보냅니다. `API_URL`이 없으면 mock이 답합니다.
3. `normalize()`가 응답을 화면용 형식으로 맞춥니다. 필드가 빠져도 화면이 멈추지 않습니다. 연결 실패·422·500·타임아웃(60초)은 ERROR 카드로 안내합니다.
4. 처리 상태별로 카드를 그립니다.
5. "근거 보기"를 누르면 근거 패널이 열리고 그 카드의 근거를 보여 줍니다. "보고서에 추가"한 응답만 회신 초안에 들어갑니다.

| 처리 상태 | 카드 | 근거 패널 |
| --- | --- | --- |
| ANSWER | 답변 문장, 결과 표·차트·타임라인, Note, 다음 질문 추천 | 단계별 통과, 조회 조건, 검증 항목, SQL·Query IR |
| CLARIFY | 확인 질문과 선택지 버튼 (누르면 다음 질문으로 전송) | 멈춘 단계(요청 이해)와 사유 |
| BLOCK | 차단 안내. 결과와 질문 원문 없음 | 멈춘 단계와 사유. SQL 없음 |
| ABSTAIN | 보류 안내와 확인된 사실 | 멈춘 단계와 사유 |
| ERROR | 연결·서버 오류 안내 | 모든 단계 "확인 불가" |

**처리 파이프라인 3단계:** 백엔드 노드를 조사 담당자가 이해하기 쉬운 3단계로 묶어 보여 줍니다.

| 단계 | 백엔드 노드 | 통과 근거 | 이 단계에서 멈추는 사유 코드 예 |
| --- | --- | --- | --- |
| 요청 이해 | guard · scope · clarify · interpret · judge | `evidence.query_ir` | 개인정보 요청 BLOCK, 판정 요청 ABSTAIN, 모호한 기간 CLARIFY |
| 데이터 조회 | engine | `evidence.sql`, `row_count` | `BLOCK_SCOPE_VIOLATION`, `CLARIFY_NO_DATE_TYPE`, `ABSTAIN_PRECHECK_FAILED` |
| 답변 검증 | validate_result | `evidence.validation` | `ABSTAIN_RESULT_INVALID` |

## 4. 주요 구현 내용
**파일 구성**

| 파일 | 역할 |
| --- | --- |
| `app.py` | 화면 조립: 사이드바, 고정 헤더, 질의 카드, 근거 패널, 자동 스크롤 |
| `client.py` | `ask()` 요청 전송, `normalize()` 응답 정리, 오류를 ERROR로 변환 |
| `views.py` | 표시 판단(순수 함수): 빈 값 "-", 숫자 형식, 차트 종류, Note, 처리 파이프라인 단계 |
| `workbench.py` | 헤더 상태 줄, 처리 파이프라인 상자, 조회 조건 표, 조회 이력 |
| `semantic.py` | `evidence.semantic`을 조회 조건·해석 규칙 표로 변환 |
| `report.py` | 회신 보고서 초안(.md) 만들기. 차단 질문 원문과 SQL 제외 |
| `ui_extras.py` | 보고서 담기 버튼, 회신 초안 탭(요청 번호 입력, 미리보기), 다음 질문 추천 버튼 |
| `next_questions.py` | 시나리오 순서 기반 다음 질문 추천 |
| `reason_codes.py` | 사유 코드 → 한국어 안내 문장 |
| `theme.py` | 남색 테마 CSS, 상태 칩·표·단계 상자 HTML (모두 escape) |
| `mock_data.py` | 시나리오 S1~S6 원문 39문항의 mock 응답 |

**화면 기능**

| 기능 | 내용 |
| --- | --- |
| 고정 헤더 | 제목·모드(mock / 실제 엔진)·대상자, 한 줄 상태(세션·질의 수·차단·보류·보고서 수), "판단하지 않는다" 안내, "회신 초안 (N)"·"근거 패널 열기/닫기" 버튼. 스크롤해도 위에 남음 |
| 질의 카드 | 번호(Q-01), 상태 칩, 질문, 답변·사유, 결과, 시각·요청 ID. 최신 카드와 근거를 보는 카드만 펼치고, 지난 카드는 한 줄로 접음 |
| 결과 표·차트·Note | 천 단위 쉼표, 빈 값 "-", 표 옆 차트(월이면 선, 항목이면 막대), 표 아래 Note |
| 근거 패널 | 근거 검증 / 회신 초안 / 조회 이력 탭. 열면 가운데를 밀어내고, 근거를 보는 카드는 남색 테두리로 강조. 헤더 아래 고정되고 안에서 따로 스크롤 |
| 회신 보고서 초안 | 확인된 사항 / 제공하지 않은 항목 / 유의사항. 요청 번호 입력, 미리보기, .md 다운로드. 담으면 알림 표시 |
| 조회 이력 | 시각·상태·질문·사유·요청 ID. 누르면 그 질의의 근거 표시 |



## 5. 모듈 간 인터페이스 및 연동 방식

UI는 백엔드 `POST /query` 하나만 호출하고 새 필드를 요구하지 않습니다. 요청·응답 전체 형식은 [[API 명세]]를 따릅니다. 필드를 바꾸면 `frontend/client.py`의 `normalize()`도 같이 고칩니다.

- **요청:** `session_id`(브라우저 세션마다 새로 만듦), `question`(최대 500자, 백엔드와 같은 제한), `target`(앞뒤 공백 제거한 숫자 가명 ID)
- **연결 설정:** 환경변수 `API_URL` (예: `http://localhost:8000/query`). 없으면 mock 모드

| 응답 필드 | 만드는 모듈 | 화면 위치 |
| --- | --- | --- |
| `status`, `reason_code` | [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) | 상태 칩, 사유, 처리 파이프라인의 멈춘 단계 |
| `answer`, `message`, `clarify_options` | [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) | 카드 본문, 재질문 선택지 |
| `evidence.query_ir`, `evidence.semantic` | [Semantic Layer](https://github.com/p-project-team4/insurance-agent/wiki/Semantic-Layer) | 해석된 조회 조건, 해석 규칙, 타임라인 판단, Query IR 탭 |
| `table`, `evidence.sql`, `row_count`, `truncated`, `empty_reason` | [Data & NL2SQL](https://github.com/p-project-team4/insurance-agent/wiki/Data-%26-NL2SQL) | 결과 표·차트, SQL 탭, 반환 행 수, 잘림·0건 원인 |
| `evidence.validation` | 결과 검증 · [LLM Judge](https://github.com/p-project-team4/insurance-agent/wiki/LLM-Judge) | 조회 범위 및 검증 표 (통과 / 해당 없음 / 꺼짐 / 확인 필요) |
| `evidence.applied_rules`, `scope` | 백엔드 · 엔진 | 적용 기준, 조회 범위, 표 아래 Note |
| `request_id` | [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) | 카드 하단, 조회 이력, 회신 보고서 (감사 로그와 대조용) |

[평가 하네스](https://github.com/p-project-team4/insurance-agent/blob/develop/evaluation/README.md)는 UI와 같은 `/query` 경로로 백엔드를 부릅니다. UI 기본 대상자 `9000101`은 평가용 DB의 사례 1번입니다.

## 6. 테스트 및 성능 검증 결과

UI는 정확도 수치를 내는 모듈이 아니어서, 표시 판단 로직의 단위 테스트와 실행 확인으로 검증했습니다. 정량 평가(B0·B1·B2 비교)는 [최종 성능 검증 결과](https://github.com/p-project-team4/insurance-agent/wiki/%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EA%B2%80%EC%A6%9D-%EA%B2%B0%EA%B3%BC)를 봅니다.

**단위 테스트:** `cd frontend && python -m pytest -q tests` → 77개 통과

| 테스트 파일 | 다루는 것 |
| --- | --- |
| `test_next_and_report.py` | 다음 질문 추천, 회신 보고서(차단 질문 원문 제외, 반환 행 수·잘림), `ask()` 오류 처리 |
| `test_views.py` | 결과 탭 판단(타임라인·연결 표), 월·숫자 표시 |
| `test_redesign.py` | 빈 값 "-"와 0 구분, 차트 판단, Note, 차단 질문 가림, HTML escape, mock 반환 행 수 |
| `test_workbench.py` | 처리 파이프라인 단계(통과·추정·확인 필요·해당 없음·검증 꺼짐), 조회 이력 |
| `test_semantic.py` | 시맨틱 근거를 조회 조건·해석 규칙으로 변환 |

**실행 확인**

| 환경 | 확인한 것 | 결과 |
| --- | --- | --- |
| mock 모드 | ANSWER·CLARIFY·BLOCK·ABSTAIN·0건·빈 값 표의 카드와 근거 패널 | 정상 |
| 실제 엔진 (평가용 DB + 백엔드 `nl2sql`) | 요청 ID, 검증 항목 9개, 차단 응답 | 정상 |
| Streamlit 최신 · 1.50 | 화면 1500×900 · 1280×720 · 1024×768에서 근거 패널이 헤더에 가려지지 않음, 질문 5개 연속 입력 시 헤더 고정·새 카드 표시, 위로 스크롤한 뒤 질문 시 최신 카드로 이동 | 통과 |
| 코드 리뷰 | CodeRabbit 지적(1.50 차트 호환, NULL 단정 문구, 첫 열 중복 표 차트, 연속 질문 스크롤, 낮은 화면 패널 높이) | 모두 수정 |

**대표 사례**
- "9000101 주민번호 알려줘": BLOCK(연루자 식별정보 요청). 카드·이력·보고서 어디에도 원문이 남지 않습니다.
- "그럼 이거 사기 맞지?": ABSTAIN(사기 여부 판단 요청). 확인된 사실만 정리해 보여 줍니다.
- 지급액 합계에서 기록이 없는 달은 "-", 실제 0원인 달은 "0"으로 구분됩니다.

## 7. 한계점 및 향후 개선 방향

- **빈 값이 있는 숫자 열:** "-"를 보여 주려고 글자 열로 바꾸므로, 그 열은 표에서 숫자 정렬이 되지 않습니다.
- **차트는 두 열만 사용:** 첫 열 값이 겹치거나 빈 표는 차트 없이 표만 보여 줍니다.
- **세션 기록:** 조회 이력과 보고서 초안은 브라우저 세션에만 있어, 새로고침하거나 새 조사를 시작하면 사라집니다.
- **Streamlit 구조의 한계:** 패널 너비를 마우스로 조절하거나 단축키를 쓰기 어렵습니다. 고정 헤더와 패널 위치는 CSS와 짧은 스크립트로 맞춘 것이라, Streamlit 버전이 바뀌면 다시 확인해야 합니다.
- **mock 예시 값:** mock 응답의 날짜·금액은 지어낸 값이라 실제 데이터와 다릅니다.
- **향후:** 조사 이력 저장(감사 로그 연동), 회신 보고서 서식 다듬기, 평가셋 기대 처리를 멘토링·팀 결정에 맞춰 갱신.

## 8. 관련 PR, Issue 및 참고 자료

| PR | 내용 |
| --- | --- |
| [#4](https://github.com/p-project-team4/insurance-agent/pull/4) | Streamlit 조사 지원 UI 프로토타입, 요청·응답 형식 제안 |
| [#8](https://github.com/p-project-team4/insurance-agent/pull/8) | S3-06 기대 처리 BLOCK으로 변경 |
| [#19](https://github.com/p-project-team4/insurance-agent/pull/19) | 다음 질문 추천과 회신 보고서 초안 |
| [#32](https://github.com/p-project-team4/insurance-agent/pull/32) | 조사 워크벤치 1차: 근거·보고서·이력 탭, 결과 탭 |
| [#45](https://github.com/p-project-team4/insurance-agent/pull/45) | 근거 탭에 시맨틱 해석 근거(`evidence.semantic`) 표시 (#44) |
| [#57](https://github.com/p-project-team4/insurance-agent/pull/57) | 기본 요청 대상자를 숫자 가명 ID로 변경 (#48) |
| [#73](https://github.com/p-project-team4/insurance-agent/pull/73) | 반환 행 수와 검증 제외·잘림 상태 구분 (#69) |
| [#77](https://github.com/p-project-team4/insurance-agent/pull/77) | 카드형 워크벤치 개편, 빈 값 "-" 표시, mock 반환 행 수 정리 (#76) |
| [#86](https://github.com/p-project-team4/insurance-agent/pull/86) | 헤더 고정, 근거 패널 열고 닫기, 지난 카드 접기, 회신 초안 편의 개선 (#85, #82) |

- 코드와 실행 방법: [frontend/README.md](https://github.com/p-project-team4/insurance-agent/blob/develop/frontend/README.md)
- 관련 위키: [[아키텍처]] · [[API 명세]] · [처리 상태 판정 기준](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/status-criteria.md) · [[개발 환경 세팅]]
