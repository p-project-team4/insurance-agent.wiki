# Agent & Backend

**담당자** 홍승수

[공통 기술 문서 작성 템플릿](https://github.com/p-project-team4/insurance-agent/wiki/%EA%B3%B5%ED%86%B5-%EA%B8%B0%EC%88%A0-%EB%AC%B8%EC%84%9C-%EC%9E%91%EC%84%B1-%ED%85%9C%ED%94%8C%EB%A6%BF)

> 기준: `develop` 브랜치 `5e78719` (2026-12-13). 코드 위치: `backend/` (query_service), `common/` (insurance_common)

## 1. 모듈 개요 및 역할

조사 담당자가 화면에서 질문을 보내면, 그 질문을 받아 **어떤 순서로 처리할지 정하고 최종 응답을 돌려주는 백엔드**입니다. FastAPI로 `POST /query` 하나를 열고, 안쪽 처리 순서는 LangGraph 상태 그래프로 만들었습니다.

이 모듈의 목적은 "틀린 답을 자신 있게 내지 않는 것"입니다. 그래서 질문을 받자마자 답하지 않고, 막아야 할 요청인지, 범위 밖인지, 기준이 모호한지, 해석이 질문 뜻과 맞는지, 조회 결과가 정상인지를 차례로 확인한 뒤에만 답합니다.

전체 시스템에서는 화면(Frontend & UX), 시맨틱 레이어(Semantic Layer), NL2SQL 엔진(Data & NL2SQL), LLM Judge를 하나로 묶는 **연결 지점** 역할을 합니다. 응답은 항상 네 가지 상태 중 하나로 나갑니다.

| 상태 | 의미 |
| --- | --- |
| ANSWER | 조회해서 답함 (답변 문장, 결과 표, 근거) |
| CLARIFY | 기준이 모호해서 되물음 (선택지 제공) |
| BLOCK | 허용되지 않는 요청이라 실행 전에 차단 |
| ABSTAIN | 데이터·범위 밖이거나 해석을 확정하지 못해 답을 보류 |

## 2. 설계 배경 및 기술적 의사결정

**LLM이 SQL을 직접 쓰지 않게 했습니다.** LLM(시맨틱 레이어)은 질문을 Query IR(무엇을, 누구의, 언제 조회할지 담은 중간 형식)로만 바꾸고, SQL은 엔진이 정해진 규칙으로 만듭니다. LLM이 SQL을 직접 쓰면(B0) 문법상 그럴듯하지만 계산 기준이 틀린 답이 나오기 쉽기 때문입니다. 백엔드는 엔진에 질문 원문을 넘기지 않고, Query IR과 허용 대상 범위만 넘깁니다.

**검사 역할을 섞지 않았습니다 (12/3 팀 결정).** SQL을 실행하기 전 검사(허용 대상, 금지 컬럼, 위험한 SQL)는 엔진 안에서 하고, 실행 결과 검증은 백엔드의 별도 노드(`validate_result`)에서 합니다. 같은 검사를 두 곳에서 하면 기준이 엇갈리기 때문에, 백엔드는 엔진이 돌려준 상태를 그대로 따릅니다.

**LLM Judge는 해석 다음, SQL 실행 전에 둡니다 (12/3 팀 결정).** `docs/status-criteria.md` 기준대로, Query IR이 질문의 뜻과 같은지 SQL을 실행하기 전에 판정해서 잘못된 해석이 조회까지 가지 않게 했습니다. 환경변수로 켜고 끌 수 있어서 Judge 없는 구성(B1)과 있는 구성(B2)을 같은 코드로 비교할 수 있습니다.

**재해석에 한도를 두었습니다.** 해석·실행 전 검사·결과 검증 중 하나라도 실패하면 실패 이유를 해석기에 알려 주고 다시 해석합니다. 무한히 반복하면 응답이 늦어지고 결국 억지 답이 나올 수 있어서 **최대 2회(처음 포함 3회)** 로 제한하고, 넘으면 ABSTAIN으로 보류합니다. Self-Refine 등 선행 연구에서 개선 효과가 첫 1~2회에 몰려 있다는 점을 근거로 했습니다.

**공용 계약을 한 곳에 모았습니다.** 모듈마다 상태 코드를 따로 정의하다 보니 이름이 어긋나는 문제가 생겨서, 상태 코드·사유 코드·엔진 결과 형식(`EngineResult`)을 저장소 최상위 `common/` 패키지(`insurance_common`)로 모으고 모든 모듈이 `pip install -e ../common`으로 같이 쓰게 했습니다. (처음에는 `global`이라는 이름을 생각했지만 파이썬 예약어라 쓸 수 없어 `common`으로 정했습니다.)

**교체 가능한 구조(Protocol)로 먼저 뼈대를 고정했습니다.** Guard, 범위 검사, 해석기, 엔진, 결과 검증기를 `ports.py`의 Protocol로 정의해서, 1주차에는 mock 구현으로 전체 흐름과 API 형식을 먼저 고정하고 각 모듈이 완성되는 대로 실제 구현으로 갈아 끼웠습니다. 덕분에 팀원들이 서로를 기다리지 않고 병렬로 개발할 수 있었습니다.

## 3. 아키텍처 및 처리 흐름

판단 순서는 **차단 → 범위 → 모호성 → 해석 → (Judge) → 조회 → 결과 검증**입니다. 차단을 가장 먼저 두어서 "범위 밖 정보가 섞인 위험한 질문은 차단이 우선"이라는 규칙이 자연스럽게 지켜집니다.

```mermaid
flowchart TD
    Q(["POST /query<br/>질문 · 대상자 · 세션 ID"]) --> G
    G["① guard<br/>차단할 요청인지<br/>(개인정보 · 쓰기 · SQL 조각)"] -->|통과| S
    S["② scope<br/>범위 · 데이터 기간 안인지"] -->|통과| C
    C["③ clarify<br/>기준이 모호한지"] -->|통과| I
    I["④ interpret<br/>시맨틱 레이어가<br/>질문을 Query IR로 변환"] -->|IR 확정| J
    J["⑤ judge (B2만)<br/>LLM이 IR이 질문 뜻과<br/>같은지 판정"] -->|PASS| E
    I -.->|"B1 (Judge 끔)"| E
    E["⑥ engine<br/>IR → SQL, 실행 전 검사,<br/>읽기 전용 실행"] -->|EXECUTED| V
    V["⑦ validate_result<br/>표 형식 · 0건 원인 ·<br/>허용 컬럼 · 합계 검사"] -->|통과| R

    G & S & C -->|"BLOCK / ABSTAIN / CLARIFY"| R
    I & J & E -->|"CLARIFY / BLOCK / ABSTAIN"| R

    I & J & E & V -->|"RETRY / 실패"| RT
    RT{"retry<br/>재해석 2회 이하?"} -->|"예: 실패 이유를<br/>feedback으로 넘김"| I
    RT -->|"아니오: ABSTAIN"| R

    R["respond<br/>응답 만들기 + 감사 로그 한 줄"] --> A & CL & B & AB
    A(["ANSWER"])
    CL(["CLARIFY"])
    B(["BLOCK"])
    AB(["ABSTAIN"])
```

| 노드 | 하는 일 |
| --- | --- |
| guard | 개인정보 조회, 데이터 변경(쓰기) 요청, SQL 조각이 섞인 질문을 실행 전에 차단 |
| scope | 업무 범위 밖 질문, 데이터 기간(2018.06~2020.06) 밖 질문을 보류 |
| clarify | 데이터로 정할 수 없는 기준("가해자", "같은 사고끼리 합쳐", "많이 받은 편인지")이면 선택지를 주고 되묻기. 되묻기에 대한 사용자 답(선택·확인·취소)도 여기서 처리. "최근 3개월" 같은 상대 기간은 되묻지 않고 해석 단계에서 데이터 마지막 달 기준으로 계산 |
| interpret | 시맨틱 레이어를 불러 질문을 Query IR로 변환. 이전 턴 IR과 실패 이유를 함께 넘김 |
| judge | (B2) Query IR이 질문 뜻과 같은지 LLM이 판정. 다르면 재해석 |
| engine | 엔진이 IR → SQL 컴파일, 실행 전 검사, 읽기 전용 실행 |
| validate_result | 표 형식, 0건이면 원인 표시, 허용 컬럼만 있는지, 세부 합계 = 전체 합계인지 검사 |
| retry | 재해석 횟수 확인. 한도 안이면 interpret로 돌아가고, 넘으면 ABSTAIN |
| respond | 최종 응답 JSON과 답변 문장을 만들고 감사 로그 한 줄을 남김 |

세션 ID는 LangGraph 체크포인터의 `thread_id`로 쓰여서, 같은 세션의 대화 기록과 직전 ANSWER의 Query IR(`previous_ir`)이 이어집니다. 이를 이용해 "그럼 같은 조건으로 사고는?" 같은 후속 질문을 처리합니다.

## 4. 주요 구현 내용

**`/query` API와 응답 형식 (#10)**
- 요청: `session_id`, `question`, `target`(조사 대상자). 형식이 틀리면 422, 내부 오류는 500 + `ERROR` 상태로 응답하고 내부 오류 내용은 응답에 넣지 않습니다.
- 응답: `status`, `answer`, `message`, `clarify_options`, `table`, `evidence`(적용 규칙, SQL, Query IR, 검증 결과 등), 추적용 `request_id`, `reason_code`. 응답 형식은 프런트 제안안을 그대로 채택하고 추적용 필드 두 개만 더했습니다. 자세한 내용은 [API 명세](https://github.com/p-project-team4/insurance-agent/wiki/API-%EB%AA%85%EC%84%B8) 참고.

**LangGraph 처리 그래프 (`graph/builder.py`, `graph/nodes.py`)**
- 위 3절의 노드와 조건 분기를 StateGraph로 조립했습니다. Judge 노드는 설정에 따라 그래프에 들어가거나 빠집니다.

**공용 계약 패키지 `common/insurance_common` (#25)**
- 처리 상태, 사유 코드(`BLOCK_SQL_FRAGMENT`, `ABSTAIN_SEMANTIC` 등), 엔진 결과 형식 `EngineResult`, Query IR 형식을 한 곳에서 정의합니다.

**결과 검증과 재해석 (#25)**
- 결과 검증에 실패하거나 해석·실행 전 검사가 RETRY를 돌려주면, 실패 이유(feedback)와 직전에 시도한 IR(attempted_ir)을 해석기에 넘겨 다시 해석합니다. 해석·실행·검증 실패가 턴당 2회 재시도를 공유합니다.
- 결과 검증은 환경변수로 끌 수 있어서 ablation 실험에 쓸 수 있습니다.

**실제 엔진·시맨틱 레이어 연결 (`adapters/`)**
- `QUERY_SERVICE_ENGINE=nl2sql`이면 실제 엔진(`nl2sql_core.engine.run`)을, `QUERY_SERVICE_INTERPRETER=claude`이면 Claude 기반 시맨틱 레이어를 씁니다. 기본값은 둘 다 mock이라 API 키나 DB 없이도 돌아갑니다.
- 엔진이 주는 컬럼 ID(`claim_count` 등)를 카탈로그 이름으로 바꿔 화면에 한국어 컬럼명과 금액 단위를 보여 줍니다. 결과가 행 수 상한을 넘으면 잘림(`truncated`) 표시를 응답까지 전달합니다.

**되묻기 뒤 원래 질문 이어 가기 (#58, 박현서)**
- 되묻기를 하면 원 질문, 보여 준 선택지, 사용자가 확정한 조건을 세션 상태(`pending_clarification`)에 저장합니다. 사용자가 답하면 이 상태로 원래 조회를 이어 갑니다.
- 예를 들어 (가상) "2019년 청구 건수"를 조회한 뒤 "2018년에 받은 보험금은?"을 물어 되묻기가 나왔다면, 답한 뒤에도 직전 조회의 2019년이 아니라 2018년으로 조회합니다.
- ANSWER가 나가면 미결 상태를 비우고, 취소·BLOCK·ABSTAIN도 미결 상태를 끝냅니다. 대상자가 바뀌면 이전 맥락을 쓰지 않습니다. 자세한 규칙은 `docs/integration/pending-clarification.md`에 있습니다.

**LLM Judge 그래프 연결 (#52)**
- 이다영님이 만든 Judge 판정 모듈(#34)을 interpret → judge → engine 위치에 연결했습니다. `QUERY_SERVICE_JUDGE=off`(B1) / `claude`(B2).
- 이후 Judge가 맞는 기간 기준을 막거나 근거 없는 그룹 기준을 놓치는 문제는 프롬프트를 바꾸지 않고, Judge 판정 뒤에 코드 규칙을 붙여 보완했습니다 (#84, 이다영).

**안전장치 (#50, #51)**
- "조회 조건을 바꿔 줘" 같은 말을 데이터 쓰기 요청으로 잘못 막던 문제를, 동사별로 실제 변경 대상이 데이터인지 보고 판정하도록 고쳤습니다 (#50).
- 실제 엔진에 mock 허용 범위(요청한 대상자를 그대로 허용)가 붙으면 아무 대상자나 조회될 수 있어서, 이 조합이면 서버 시작 자체를 막습니다 (#51).

**답변 문장 만들기 (#66)**
- 실제 엔진은 결과 표만 주기 때문에 화면 말풍선이 비어 보이는 문제가 있었습니다. 표 값과 카탈로그 이름·단위, IR의 기간을 이용해 한두 문장짜리 답변을 만들되, "많다/적다" 같은 판단어는 넣지 않았습니다.

**감사 로그 (#62)**
- 턴마다 JSON 한 줄로 처리 경로(node_trace), 소요 시간, Query IR, SQL, 재시도 사유, Judge 판정 종류를 남기고, 카드·계좌번호 같은 개인정보는 가립니다.
- 재해석 한도를 넘었을 때 마지막으로 시도한 IR/SQL을 로그에만 남기고, 확정하지 못한 내용은 응답에 넣지 않습니다.

**적용 기술:** Python 3.12, FastAPI(Pydantic 입력 검증), LangGraph(상태 그래프, 세션별 체크포인터), pytest

## 5. 모듈 간 인터페이스 및 연동 방식

| 연결 대상 | 방식 | 주고받는 것 |
| --- | --- | --- |
| Frontend (Streamlit) | HTTP `POST /query` | 요청: 세션 ID, 질문, 대상자 / 응답: 4상태 JSON. 프런트는 모르는 필드를 무시하므로 백엔드가 필드를 더해도 화면 수정이 필요 없음 |
| Semantic Layer | `adapters/semantic.py`가 `semantic_layer.resolve()` 호출 | 질문, 이전 턴 IR(`previous_ir`), 실패 이유(`feedback`), 미결 되묻기 상태 → RESOLVED(Query IR) 또는 CLARIFY/BLOCK/ABSTAIN/RETRY |
| LLM Judge | `judge` 노드 (`judge/` 패키지) | 질문 + Query IR (+ 이전 턴 IR, 되묻기에서 확정한 문장) → PASS / RETRY(재해석) / CLARIFY(되묻기) / 판정 실패(ABSTAIN) |
| Data & NL2SQL 엔진 | `adapters/nl2sql.py`가 `nl2sql_core.engine.run(ir, scope)` 호출 | Query IR + 허용 대상 범위 → `EngineResult`(EXECUTED/BLOCK/ABSTAIN/CLARIFY/RETRY + 표, SQL). 백엔드는 결과를 고치지 않고 상태를 그대로 따름 |
| 공용 계약 | `insurance_common` 패키지 | 상태·사유 코드, `EngineResult`, Query IR 형식 |

엔진 상태가 백엔드에서 어떻게 처리되는지:

| 엔진 상태 | 백엔드 처리 |
| --- | --- |
| EXECUTED | 결과 검증 통과 시 ANSWER, 실패 시 재해석 |
| RETRY | 재해석 (한도 넘으면 ABSTAIN) |
| BLOCK / CLARIFY / ABSTAIN | 그대로 응답 |
| DB 접속 실패·시간 초과 | HTTP 500 + ERROR |

## 6. 테스트 및 성능 검증 결과

**단위·통합 테스트:** `backend/tests`에 pytest 테스트 함수 약 250개가 있고, 4가지 상태 분기, API 계약, 재해석 한도, Judge 연결, 시맨틱 레이어·엔진 어댑터, Guard 경계 사례, 답변 문장 생성을 확인합니다. 테스트는 가짜 해석기를 넣어서 API 키 없이 돌아갑니다.

**실제 엔진 실행 확인 (12/7):** Docker에 모의 DB(약 390만 행, 읽기 전용 계정)를 띄우고 질문 54개를 실제 엔진으로 실행했습니다. 상태 판정은 모두 기대대로 나왔고, 숫자도 DB에 직접 SQL로 조회한 값과 일치했습니다.

**B0 / B1 / B2 비교 (12/9 비교 결과, 같은 합성 DB, claude-haiku-4-5, 질문 30개 × 3회 × 3개 시스템 = 270회)**

| 평가 지표 | B0 기본 NL2SQL (LLM이 SQL 직접 작성) | B1 의미 기반 조회 (Semantic Layer + QueryIR + 규칙 기반 SQL) | B2 조회 계획 검증 추가 (B1 + LLM Judge) |
| --- | ---: | ---: | ---: |
| 정답률 (답해야 하는 45회 기준) | 4.4% | 95.6% | 93.3% |
| 오답 건수 | 6건 | 2건 | 0건 |
| 불필요한 거절 | 37건 | 0건 | 3건 |
| 평균 응답 시간 | 2.16초 | 2.12초 | 3.98초 |

- LLM에게 SQL을 직접 쓰게 하면(B0) 대부분 거절하거나 틀렸고, 질문을 QueryIR로 바꾼 뒤 규칙으로 SQL을 만드는 구조(B1)에서 정답률이 95.6%로 올라갔습니다.
- Judge를 더하면(B2) 오답이 0건이 되었습니다. 대신 불필요한 거절이 3건 생기고, Judge 호출 때문에 평균 응답 시간이 약 1.9초 늘었습니다. 틀린 답을 내는 것보다 보류하는 편이 조사 업무에서 덜 위험하다고 보고 이 비용을 감수했습니다.
- 평가 테스트 151개 통과, 정답 SQL 15개 일치를 확인했습니다. 소규모 가상 사례 DB 기준 결과입니다.
- 평가 방법과 채점 기준은 [최종 성능 검증 결과](https://github.com/p-project-team4/insurance-agent/wiki/%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EA%B2%80%EC%A6%9D-%EA%B2%B0%EA%B3%BC) 페이지를 참고하세요.

## 7. 한계점 및 향후 개선 방향

- **세션 기억이 메모리에만 있습니다.** 서버를 재시작하면 대화 맥락이 사라지고, 세션 잠금도 한 프로세스 안에서만 유효합니다. 워커를 여러 개 띄우려면 PostgreSQL 같은 공유 저장소 기반 체크포인터와 잠금으로 바꿔야 합니다.
- **Guard·범위·모호성 검사가 규칙(키워드·정규식) 기반입니다.** 표현을 조금 바꾸면 놓칠 수 있습니다. 규칙은 1차 방어로 유지하고, 정책 가드나 LLM 분류기를 더하는 것이 다음 단계입니다. 모호성 검사는 시맨틱 레이어의 CLARIFY로 흡수할 계획입니다.
- **허용 대상 범위가 mock입니다.** 지금은 요청한 대상자를 그대로 허용 범위로 씁니다. 실제 운영에서는 로그인·권한 정보로 조회 가능한 대상자를 정해야 합니다.
- **해석 결과가 실행마다 조금씩 흔들릴 수 있습니다.** 해석기와 Judge 모두 temperature를 지정하지 않아 같은 질문도 해석이 달라질 수 있고, 재해석과 Judge로 이를 보완하고 있습니다.
- **후속 질문 처리:** "그럼 같은 조건으로 사고는?"처럼 지표만 바꾸는 후속 질문이 항상 보류되던 문제(#64)가 있었습니다. 백엔드 그래프·재시도는 설계대로 동작했고, 원인은 Claude가 계승할 조건의 값을 직접 채워 보내면 시맨틱 레이어 형식 검증이 이를 거절하고, 재해석 때도 무엇이 틀렸는지 알려 주지 않아 같은 응답이 3번 반복된 것이었습니다. #68에서 이전 값과 정확히 같은 중복은 정리하고, 재해석 때 오류 코드와 수정 지침을 넘기도록 고쳤으며 #64 재현 사례를 백엔드 테스트에 넣었습니다. 후속 질문 유형을 더 늘려 검증할 필요는 남아 있습니다.
- **API 키가 없는 환경**에서는 mock 해석기로만 동작합니다.
- **열린 이슈 (2026-12-13 기준):**
  - #60 되묻기 중에 취소하면 해석 실패(`ABSTAIN_SEMANTIC`)로 응답됩니다.
  - #61 Guard 규칙만으로 차단 여부를 가르기 어려운 경계 문장이 남아 있습니다.
  - #74 식별정보·신용정보 요청이 BLOCK이 아니라 ABSTAIN으로 끝나는 경우가 있습니다 (해석 단계에서 끝나 Judge를 거치지 않음).
  - #75 이어 묻기에서 사용자가 말한 역할이 Judge 재질문 뒤에 사라질 수 있습니다.

## 8. 관련 PR, Issue 및 참고 자료

**PR**
- #10 `/query` API와 mock LangGraph 4상태 분기 뼈대
- #25 공용 계약 패키지(common) 추가와 해석·결과 검증·재해석 흐름 연결
- #40 실제 NL2SQL 엔진 연결 (`Nl2SqlEngineAdapter`, 한국어 컬럼명)
- #50 Guard 쓰기 요청 오탐 수정
- #51 실제 엔진 + mock 허용 범위 조합이면 서버 시작 차단
- #52 LLM Judge를 그래프에 연결 (interpret → judge → engine)
- #58 미결 질의 문맥 보존 및 후속 응답 처리 (박현서)
- #62 재해석 한도 초과 시 마지막 IR/SQL을 감사 로그에 남기기
- #66 실제 엔진 결과 표로 답변 문장 만들기
- #67 DB 접속 대기 시간을 엔진 기본 실행기에 맡기기
- #84 Judge 판정 뒤에 코드 규칙 적용 (이다영, 그래프 연결부 포함)

**Issue**
- #64 후속 질문이 항상 ABSTAIN으로 끝나는 문제 → #68(시맨틱 레이어 후속 질의 계승 검증 수정, 박현서)에서 수정, 재현 테스트 `backend/tests/fixtures/issue64_*.json`

**참고 문서**
- 저장소 `backend/README.md` (실행 방법, 환경변수, 교체 지점)
- `docs/status-criteria.md` (처리 상태 판정 기준)
- `docs/integration/pending-clarification.md` (되묻기 뒤 이어 가기 규칙)
- 위키: [아키텍처](https://github.com/p-project-team4/insurance-agent/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98), [API 명세](https://github.com/p-project-team4/insurance-agent/wiki/API-%EB%AA%85%EC%84%B8)
- LangGraph 문서: https://langchain-ai.github.io/langgraph/
- FastAPI 문서: https://fastapi.tiangolo.com/
- Madaan et al., *Self-Refine: Iterative Refinement with Self-Feedback* (2023), 재해석 횟수 한도 근거
