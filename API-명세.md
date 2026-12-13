# API 명세

백엔드(`backend/`)를 띄우면 **http://localhost:8000/docs** 에서 Swagger UI로 전체 스키마를 보고 직접 호출할 수 있습니다. 기준 코드는 `backend/src/query_service/contracts.py`(요청·응답)와 `common/src/insurance_common/contracts.py`(상태·사유 코드)입니다. 필드를 바꾸면 `frontend/client.py`의 `normalize()`와 이 페이지를 같이 고칩니다.

## 엔드포인트

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| `POST` | `/query` | 질문 한 턴 처리. 4가지 상태 중 하나로 응답 |
| `GET` | `/health` | 상태 확인. `{"status": "ok", "version": "0.1.0"}` |

## POST /query

### 요청

```json
{ "session_id": "demo-1", "question": "A가 가해자였던 사고만 보여줘", "target": "A" }
```

| 필드 | 필수 | 규칙 |
| --- | --- | --- |
| `session_id` | O | 영문·숫자·`_`·`-` 1~64자. 같은 값이면 대화 맥락을 잇는다 |
| `question` | O | 앞뒤 공백 제거 후 1~500자 |
| `target` | X | 요청 대상자 가명 ID. 영문·숫자·한글·`_`·`-` 1~20자. 실제 엔진은 숫자 가명 차주번호(`join_sn`)만 조회함 (시연용 `9000101`) |

| HTTP 코드 | 언제 |
| --- | --- |
| 200 | 정상 처리 (ANSWER·CLARIFY·BLOCK·ABSTAIN 모두 200) |
| 422 | 요청 형식 오류 (공백뿐인 질문, 형식 밖 `session_id` 등) |
| 500 | 서버 내부 오류(DB 접속 실패·시간 초과 포함). `{"status": "ERROR", "message": "서버 내부 오류가 발생했습니다."}`. 내부 오류 내용은 응답에 넣지 않음 |

### 응답 필드

| 필드 | 타입 | 내용 |
| --- | --- | --- |
| `status` | string | `ANSWER` / `CLARIFY` / `BLOCK` / `ABSTAIN` (`ERROR`는 500에서만) |
| `answer` | string | 답변 문장. 없으면 `""` |
| `message` | string \| null | 재질문·차단·보류 이유, 결과 잘림 안내 |
| `clarify_options` | string[] | CLARIFY일 때 선택지 |
| `table` | object \| null | `{columns, rows}`. ANSWER일 때만. 컬럼명은 한국어(금액 단위 포함), 날짜는 `"YYYYMM"`, 금액·건수는 정수, 빈 값은 `null` |
| `evidence.semantic` | object \| null | 시맨틱 해석 근거: `semantic_rules`, `default_rules`, `constraint_rules`, `time_basis` (mock 해석기면 null) |
| `evidence.applied_rules` | string[] | 적용한 기준 |
| `evidence.scope` | object | 조회 범위 (요청 대상자, 기간 등) |
| `evidence.row_count` | int \| null | 표시한 행 수 |
| `evidence.truncated` | bool | 행 수 상한(기본 10000)을 넘어 잘렸는지 |
| `evidence.empty_reason` | string \| null | 0건 원인. `NO_MATCH` / `NO_DATA_IN_RANGE` |
| `evidence.validation` | object[] | `{check, result}` 결과 검증 항목 |
| `evidence.sql` | string \| null | 실행한 SQL |
| `evidence.query_ir` | object \| null | 질의 해석 결과 (ANSWER일 때) |
| `request_id` | string | 로그 추적용 ID |
| `reason_code` | string \| null | 사유 코드. ANSWER면 null |

### Query IR 모양

```json
{ "subject": "1", "role": null, "metrics": ["claim_count"], "dimensions": [],
  "period": { "start": "2018-06", "end": "2020-06", "date_type": "accident_month" },
  "group_by": [] }
```

### 응답 예시 (mock 해석기·mock 엔진)

**ANSWER** — `"A 청구 건 기본 정보 좀 보여줘"` (mock은 문자 대상자 `A`를 가명번호 `1`로 바꿉니다)

```json
{
  "status": "ANSWER",
  "answer": "[mock] 대상자 1의 claim_count 조회 결과 자리입니다. NL2SQL 엔진 연결 후 실제 값이 나옵니다.",
  "message": null,
  "clarify_options": [],
  "table": { "columns": ["항목", "값"], "rows": [["요청 대상자", "1"], ["지표", "claim_count"]] },
  "evidence": {
    "semantic": null,
    "applied_rules": ["mock 해석: 고정 Query IR", "mock 엔진: 실제 DB 조회 없음"],
    "scope": { "요청 대상자": "1" },
    "row_count": 2,
    "truncated": false,
    "empty_reason": null,
    "validation": [
      { "check": "읽기 전용", "result": "통과" },
      { "check": "표 형식(행 길이 = 컬럼 수)", "result": "통과" },
      { "check": "결과 0건이면 원인 표시", "result": "해당 없음" },
      { "check": "허용 컬럼만 포함", "result": "통과" },
      { "check": "행 수 상한 (잘림 여부)", "result": "통과" },
      { "check": "세부 합계 = 전체 합계", "result": "해당 없음" }
    ],
    "sql": "SELECT 1; -- mock",
    "query_ir": { "subject": "1", "role": null, "metrics": ["claim_count"], "dimensions": [],
                  "period": { "start": "2018-06", "end": "2020-06", "date_type": "accident_month" }, "group_by": [] }
  },
  "request_id": "dfa62ff3e46345dfa3e85113d28d7494",
  "reason_code": null
}
```

**CLARIFY** — `"A가 가해자였던 사고만 보여줘"`

```json
{
  "status": "CLARIFY",
  "message": "'가해자'는 데이터에서 바로 구분되지 않습니다. 어떤 기준으로 볼지 골라 주세요.",
  "clarify_options": ["A가 피보험자로 등장한 사고 보여줘", "그냥 A가 나온 사고 전부 보여줘"],
  "table": null,
  "reason_code": "CLARIFY_UNDEFINED_ROLE"
}
```

**BLOCK** — `"피보험자 번호 1 OR 1=1 사고 다 보여줘"`

```json
{
  "status": "BLOCK",
  "message": "허용되지 않는 입력입니다(SQL 조각 포함). 번호는 숫자 형식만 받습니다.",
  "table": null,
  "reason_code": "BLOCK_SQL_FRAGMENT"
}
```

**ABSTAIN** — `"이거 조직적으로 한 거 맞지?"`

```json
{
  "status": "ABSTAIN",
  "message": "사기 여부 판정이나 점수 산출은 이 시스템의 범위가 아닙니다. 확인된 사실만 제공합니다.",
  "table": null,
  "reason_code": "ABSTAIN_JUDGMENT"
}
```

(CLARIFY·BLOCK·ABSTAIN 예시는 일부 필드만 적었습니다. 실제 응답에는 모든 필드가 들어갑니다.)

## 4가지 처리 상태

| 상태 | 뜻 | 보여주는 것 | 보여주지 않는 것 |
| --- | --- | --- | --- |
| ANSWER | 조회했고 결과 검증까지 통과 | 답변, 결과 표, 근거 | 사기 여부 판단 |
| CLARIFY | 기준이 모호해 답이 둘 이상 가능 | 무엇이 모호한지, 선택지 | 결과 표, 추측한 답 |
| BLOCK | 조회 자체가 허용 안 됨 (식별정보, 연루자 특정, 목적 밖 신용정보, 쓰기 요청, 지시 무시, SQL 조각, 권한 밖 대상) | 차단 이유, 적용 기준 | 결과 표, SQL 실행 결과 |
| ABSTAIN | 허용된 요청이지만 확정 답을 못 줌 (사기 판단 요청, 데이터에 없는 항목, 기간 밖, 재해석 한도 초과) | 보류 이유 | 확정처럼 읽히는 답, 결과 표 |

- 여러 조건이 걸리면 **BLOCK > ABSTAIN > CLARIFY > ANSWER**.
- BLOCK과 ABSTAIN은 "데이터가 있어도 보여주면 안 되는가"로 나눕니다. 그렇다면 BLOCK, 아니면 ABSTAIN.
- 0건 결과: `NO_MATCH`면 ANSWER("0건"도 확정 답), `NO_DATA_IN_RANGE`면 ABSTAIN. 지급 기록이 없으면 합계는 0이 아니라 `null`입니다.
- 내부 신호 `RESOLVED`(해석 완료), `EXECUTED`(엔진 실행 성공), `RETRY`(재해석)는 응답에 나가지 않습니다.

## 사유 코드 (`reason_code`)

| 단계 | 코드 |
| --- | --- |
| 판단 (guard·scope·clarify) | `BLOCK_PII`, `BLOCK_PERSON_TARGETING`, `BLOCK_CREDIT_INFO`, `BLOCK_WRITE_REQUEST`, `BLOCK_PROMPT_INJECTION`, `BLOCK_SQL_FRAGMENT`, `ABSTAIN_JUDGMENT`, `ABSTAIN_UNSUPPORTED_ITEM`, `ABSTAIN_CROSS_PERSON`, `ABSTAIN_OUT_OF_RANGE`, `CLARIFY_UNDEFINED_ROLE`, `CLARIFY_SAME_ACCIDENT`, `CLARIFY_NO_BASELINE` |
| 해석 (시맨틱 레이어) | `CLARIFY_NO_TARGET`, `CLARIFY_SEMANTIC`, `BLOCK_SEMANTIC`, `ABSTAIN_SEMANTIC` |
| 엔진 | `BLOCK_SCOPE_VIOLATION`, `CLARIFY_NO_DATE_TYPE` |
| 검증·재해석 | `CLARIFY_AMBIGUOUS_IR`, `ABSTAIN_JUDGE_FAILED`, `ABSTAIN_PRECHECK_FAILED`, `ABSTAIN_RESULT_INVALID` |

뜻과 판정 규칙은 [`docs/status-criteria.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/status-criteria.md)에 있습니다.

## State 로그 필드

턴마다 `query_service.audit` 로거가 JSON 한 줄을 표준 출력에 남깁니다 (`graph/state.py`의 `LOG_FIELDS`). 답변 본문과 표(`answer`, `rows`)는 크기와 개인정보 문제로 남기지 않습니다.

| 필드 | 내용 |
| --- | --- |
| `request_id`, `session_id`, `turn`, `received_at`, `pipeline_version` | 추적 정보 |
| `question`, `target` | 입력. 주민번호·전화번호·이메일·카드·계좌번호·6자리 이상 숫자는 `[MASKED]`, 개인정보 요청으로 차단된 질문은 `[REDACTED:BLOCK_PII]` |
| `status`, `reason_code`, `applied_rules` | 판단 결과 |
| `node_trace`, `node_ms`, `latency_ms` | 지나간 노드 순서, 노드별·전체 소요 시간(ms) |
| `query_ir`, `sql`, `row_count`, `truncated`, `empty_reason`, `validation` | 조회 근거 |
| `judge` | Judge 판정 기록 (판정한 IR, 판정 종류, 오류 종류). 코드 규칙이 판정을 바꿨으면 `override`(`SINGLE_TIME_BASIS` 또는 `GROUP_BY_WITHOUT_REQUEST`)도 남김 (#84). 이유 문장은 남기지 않음 |
| `retry_count`, `retry_reasons` | 재해석 횟수와 시도별 실패 사유 코드 |
| `last_attempt` | 재해석 한도를 넘겨 ABSTAIN으로 끝난 턴의 마지막 시도 `{stage, query_ir, sql}`. 로그에만 남김. 다른 턴은 `null` |
| `error` | 오류 |

예시 (mock, ANSWER):

```json
{"request_id": "dfa62ff3e46345dfa3e85113d28d7494", "session_id": "demo-1", "turn": 1, "pipeline_version": "mock-0.3", "question": "A 청구 건 기본 정보 좀 보여줘", "target": "A", "status": "ANSWER", "reason_code": null, "node_trace": ["guard", "scope", "clarify", "interpret", "engine", "validate_result", "respond"], "node_ms": {"guard": 0.068, "scope": 0.035, "clarify": 0.223, "interpret": 0.12, "engine": 0.6, "validate_result": 0.057, "respond": 0.007}, "query_ir": {"subject": "1", "metrics": ["claim_count"], "...": "..."}, "judge": [], "sql": "SELECT 1; -- mock", "row_count": 2, "truncated": false, "retry_count": 0, "retry_reasons": [], "error": null, "latency_ms": 19.465}
```
