# Data & NL2SQL

**담당자** 김준혁 · 코드 `agent/` (`nl2sql_core` 패키지)

[공통 기술 문서 작성 템플릿](https://github.com/p-project-team4/insurance-agent/wiki/%EA%B3%B5%ED%86%B5-%EA%B8%B0%EC%88%A0-%EB%AC%B8%EC%84%9C-%EC%9E%91%EC%84%B1-%ED%85%9C%ED%94%8C%EB%A6%BF)

> 이 문서의 날짜·건수·금액·번호 예시는 모두 이해를 돕기 위한 **가상 값**입니다. 실제 모의DB 값은 적지 않습니다.

## 1. 모듈 개요 및 역할

`agent/`는 **조사 담당자의 질문을 실제로 DB에서 조회해 숫자를 돌려주는 엔진**입니다. 질문 해석(시맨틱 레이어)이 만든 **Query IR**(질문을 정해진 칸에 담은 조회 요청서)을 받아, SQL을 만들고, 검사하고, 읽기 전용으로 실행합니다.

```text
원본 CSV 8개 → ① 전처리 → CSV 10개 → ② 적재 → PostgreSQL 테이블 10개
Query IR → ③ 컴파일(SQL 만들기) → ④ 실행 전 검사 → ⑤ 데이터 기간 확인 → ⑥ 읽기 전용 실행 → EngineResult
```

| 맡은 일 | 내용 |
| --- | --- |
| DB 구축 | PostgreSQL 16을 Docker로 띄우고 **관리자 계정**(적재용)과 **읽기 전용 계정**(서비스 조회용)을 나눕니다. |
| 전처리·적재 | 모의DB 원본 CSV를 조회하기 쉬운 형태로 바꾸고, 검사를 통과할 때만 DB에 넣습니다. |
| SQL 컴파일 | Query IR을 SQL로 바꿉니다. **LLM은 SQL을 쓰지 않습니다.** 같은 IR이면 항상 같은 SQL이 나옵니다. |
| 실행·결과 | 실행 전 검사, 읽기 전용 실행, 결과를 공용 형식 `EngineResult`로 돌려줍니다. |

**이 모듈이 하지 않는 것:** 질문 해석, 답변 문장 만들기, LLM 호출, API. 각각 [Semantic Layer](https://github.com/p-project-team4/insurance-agent/wiki/Semantic-Layer), [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend)가 맡습니다.

## 2. 설계 배경 및 기술적 의사결정

원칙은 **"엔진이 모르는 것은 만들어 내지 않는다"**입니다. 틀린 숫자를 내는 것보다 멈추는 편이 조사 업무에는 안전합니다.

| 결정 | 이유 (안 하면 생기는 문제) | 구현 |
| --- | --- | --- |
| SQL은 컴파일러만 만든다 | LLM이 쓴 SQL은 매번 다르고, 권한 조건을 빠뜨릴 수 있습니다. | Query IR → SQL 변환을 규칙으로 고정 (`engine/compiler.py`) |
| 허용 목록에 있는 조각만 쓴다 | IR에 이상한 문자열이 들어와도 SQL에 끼어들면 안 됩니다. | 지표·차원 → 테이블·식 연결표(`engine/catalog.py`). IR 글자는 표에서 찾는 열쇠로만 씁니다. |
| 값은 모두 파라미터로 넘긴다 | 값을 SQL 글자에 붙이면 SQL 주입 위험이 있습니다. | 대상자 번호·기간은 `%s` 자리에 바인딩 |
| 대상자·권한 조건은 항상 건다 | 조건이 빠지면 다른 사람 기록까지 셉니다. | 모든 SQL에 대상자 조건을 넣고, 실행 전 검사에서 한 번 더 확인 |
| 읽기 전용 계정 + 읽기 전용 트랜잭션 | 실수로 데이터를 바꾸면 되돌리기 어렵습니다. | DB 계정 권한 + 접속마다 `READ ONLY`, `statement_timeout`을 코드에서 강제 |
| 사고·청구는 중복 없이 센다 | 한 청구에 지급 결과가 여러 줄일 수 있어 그냥 세면 부풀려집니다. | `COUNT(DISTINCT (사고번호, 청구번호))` |
| "기록 없음"과 "0원"을 구분 (#49) | 지급 기록이 없는데 0원이라고 하면 "부지급"으로 오해합니다. | 기록이 없으면 지급액 합계는 비워 두고(NULL), 건수는 0 |
| 데이터 기간 밖이면 답하지 않음 | 데이터가 없는 기간에 "0건"이라고 하면 사실과 다릅니다. | 기간이 데이터와 겹치지 않으면 `ABSTAIN_OUT_OF_RANGE` |
| 원본은 고치지 않고, 하나라도 틀리면 전부 멈춤 | 일부만 들어간 DB는 틀린 답의 원인이 됩니다. | 전처리 결과는 따로 저장, 적재는 한 트랜잭션 |

예를 들어 한 청구에 심사 결과가 2줄 있다고 해 보겠습니다.

| 사고번호 | 청구번호 | 심사 결과 |
| --- | --- | --- |
| 101 | 1 | 지급 |
| 101 | 1 | 환수 |

그냥 줄 수를 세면 청구가 **2건**이 되지만, 실제 청구는 **1건**입니다. 그래서 (사고번호, 청구번호) 쌍을 중복 없이 셉니다.

## 3. 아키텍처 및 처리 흐름

```mermaid
flowchart LR
    B["백엔드 engine 노드<br/>Nl2SqlEngineAdapter"] -->|"run(ir, scope)"| C["① 컴파일<br/>compiler.py"]
    C -->|"SQL + 값"| P["② 실행 전 검사<br/>precheck.py"]
    P --> R["③ 데이터 기간 확인<br/>executor.data_range"]
    R --> X["④ 읽기 전용 실행<br/>executor.py"]
    X --> E["EngineResult<br/>표 · SQL · 검사 항목 · 적용 규칙"]
    X --- DB[("PostgreSQL 16<br/>읽기 전용 계정")]
    C -.->|"기간 기준 없음"| CL["CLARIFY"]
    C -.->|"범위 밖 대상자"| BL["BLOCK"]
    P -.->|"검사 실패"| RT["RETRY"]
    R -.->|"기간 밖"| AB["ABSTAIN"]
```

엔진 입구 `run(ir, scope)`(`engine/entry.py`)는 아래 순서로 처리합니다.

1. **컴파일:** IR을 SQL로 바꿉니다. 기간 기준(사고발생월/지급월)이 없으면 `CLARIFY_NO_DATE_TYPE`, 허용 범위 밖 대상자면 `BLOCK_SCOPE_VIOLATION`으로 멈춥니다.
2. **실행 전 검사:** 4가지를 봅니다. 하나라도 실패하면 조회하지 않고 `RETRY_PRECHECK_FAILED`로 돌려보냅니다.
3. **데이터 기간 확인:** 요청 기간이 데이터 기간과 겹치는지 봅니다. 안 겹치면 `ABSTAIN_OUT_OF_RANGE`이고, 일부만 겹치면 "데이터가 있는 구간만 집계" 규칙을 근거에 붙입니다.
4. **실행:** 같은 트랜잭션(같은 시점의 데이터)에서 조회합니다. 시간 초과·접속 실패는 예외(`EngineError`)로 올립니다.

**처리 상태와 사유 코드**

| 엔진 결과 | 사유 코드 | 뜻 |
| --- | --- | --- |
| EXECUTED | - | 조회 성공. 백엔드가 결과 검증을 통과시키면 ANSWER |
| CLARIFY | `CLARIFY_NO_DATE_TYPE` | 기간 기준을 사용자에게 물어야 함 |
| BLOCK | `BLOCK_SCOPE_VIOLATION` | 허용 범위 밖 대상자 |
| RETRY | `RETRY_COMPILE_FAILED`, `RETRY_PRECHECK_FAILED` | IR이 잘못돼 다시 해석해야 함 (사용자에게는 안 나감) |
| ABSTAIN | `ABSTAIN_OUT_OF_RANGE` | 데이터 기간 밖이라 답을 확정할 수 없음 |
| 예외 | `ENGINE_TIMEOUT`, `ENGINE_DB_UNAVAILABLE`, `ENGINE_DB_ERROR` | 시간 초과, DB 접속 불가, DB 오류 |

## 4. 주요 구현 내용

**파일 구성**

| 파일 | 역할 |
| --- | --- |
| `compose.yaml`, `docker/postgres/init/` | PostgreSQL 16 컨테이너, 첫 기동 때 읽기 전용 계정 생성 |
| `sql/001_insurance_tables.sql` | 보험 테이블 10개 DDL (키, 인덱스) |
| `src/nl2sql_core/data/preprocess.py` | 원본 CSV 8개 → 전처리 CSV 10개, 원본과 비교 검사 |
| `src/nl2sql_core/data/load.py` | 전처리 CSV를 한 트랜잭션으로 적재, 해시·건수·합계 확인 |
| `src/nl2sql_core/engine/catalog.py` | 지표·차원 → 테이블·SQL 식 연결표 (허용 목록) |
| `src/nl2sql_core/engine/compiler.py` | Query IR → SQL + 값 + 적용 규칙 |
| `src/nl2sql_core/engine/precheck.py` | 실행 전 검사 4가지 |
| `src/nl2sql_core/engine/executor.py` | 읽기 전용 실행기 (시간 제한, 행 수 상한, 접속 대기 제한) |
| `src/nl2sql_core/engine/entry.py` | 엔진 입구 `run(ir, scope)` → `EngineResult` |
| `src/nl2sql_core/config.py` | DB 접속 정보와 제한값 설정 |

**데이터 (전처리·적재)** — 자세한 규칙은 [docs/preprocessing.md](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/preprocessing.md), 표 구조는 [docs/erd.md](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/erd.md)

- 원본 8개에 **유효기간 테이블 2개**(계약, 담보)를 더해 테이블 10개로 만듭니다. 매달 찍힌 스냅샷을 "언제부터 언제까지 이 상태였다"는 한 줄로 줄인 것입니다.
- 행을 지우지 않습니다. 완전히 같은 행도 실제로 두 번 지급한 기록일 수 있기 때문입니다.
- 같은 원본이면 결과 파일이 바이트까지 같습니다. 오류 메시지에는 값 대신 파일명·행 번호·컬럼명만 나옵니다.
- 적재는 해시·헤더·건수·합계를 확인하고, 넣은 뒤 다시 대조한 다음에만 커밋합니다. `--replace`로 다시 넣다가 실패해도 이전 데이터가 그대로 남습니다.

**지원하는 지표와 차원**

| 지표 | 뜻 | 기준 |
| --- | --- | --- |
| `claim_count` | 청구 건수 | 사고 |
| `accident_count` | 사고 건수 | 사고 |
| `investigated_claim_count` | 지급조사를 받은 청구 건수 | 지급 |
| `paid_count` | 지급 건수 | 지급 |
| `denied_count` | 부지급 건수 | 지급 |
| `paid_amount_sum` | 지급액 합계 (천원) | 지급 |

| 차원(묶는 기준) | 뜻 |
| --- | --- |
| `accident_month` | 사고발생월 |
| `payment_month` | 지급월 |
| `insurance_type` | 보험종류 (한 청구가 여러 종류에 걸리면 종류마다 한 번씩 셉니다. 그래서 종류별 합이 전체보다 클 수 있고, 이 규칙을 근거에 붙입니다.) |

**역할:** IR에 역할이 있으면 피보험자 또는 피해자로 등장한 기록만 셉니다. 없으면 둘 다 셉니다.

**실행 제한 (기본값, `agent/.env`로 바꿀 수 있음)**

| 항목 | 기본값 | 왜 |
| --- | --- | --- |
| 조회 시간 제한 | 30초 | 무거운 조회가 DB를 오래 잡지 않게 |
| 행 수 상한 | 10,000행 | 넘으면 자르고 `truncated`로 알림 |
| DB 접속 대기 제한 (#59) | 5초 | DB가 꺼져 있을 때 요청이 오래 멈추지 않게 |

**결과 예시** — 가상 값입니다.

```text
질문: "2024년 지급월별 지급액 합계는?"
IR:   metrics=[paid_amount_sum], group_by=[payment_month], period=2024-01~2024-12 (지급월 기준)
결과: | payment_month | paid_amount_sum |
      | 202403        | 1,200           |
      | 202407        |   350           |
적용 규칙: "기간은 지급월(pmnt_dt) 기준으로 건다", "대상 가명번호와 개인을 함께 확인한다" …
```

## 5. 모듈 간 인터페이스 및 연동 방식

엔진은 함수 하나로 연결됩니다. 백엔드의 `Nl2SqlEngineAdapter`(`backend/src/query_service/adapters/nl2sql.py`)가 이 함수를 부릅니다. 입력·출력 형식은 공용 패키지 `common/`(`insurance_common`)에 있어 모든 모듈이 같은 정의를 씁니다.

```python
from nl2sql_core.engine import run
result = run(ir, scope)   # ir: QueryIR, scope: Scope → EngineResult
```

| 주고받는 것 | 만드는 모듈 | 엔진이 쓰는 방법 |
| --- | --- | --- |
| `QueryIR` (대상자, 역할, 지표, 차원, 기간, 기간 기준, 묶음) | [Semantic Layer](https://github.com/p-project-team4/insurance-agent/wiki/Semantic-Layer) | 연결표에서 찾아 SQL로 바꿈 |
| `Scope` (허용 대상자 범위) | [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) | 대상자 조건을 강제하고 범위 밖이면 BLOCK |
| `EngineResult.columns`, `rows`, `row_count`, `truncated`, `empty_reason` | 이 모듈 | 백엔드 결과 검증 → [Frontend & UX](https://github.com/p-project-team4/insurance-agent/wiki/Frontend-%26-UX) 결과 표 |
| `EngineResult.sql`, `params`, `validation`, `applied_rules` | 이 모듈 | 근거 패널의 SQL·검증 항목·적용 기준, 감사 로그 |
| `EngineResult.status`, `reason_code`, `message` | 이 모듈 | 백엔드 그래프의 분기 (CLARIFY·BLOCK·RETRY·ABSTAIN) |

- 엔진 성공은 `EXECUTED`입니다. `ANSWER`는 백엔드가 결과 검증을 통과시킨 뒤에만 붙입니다.
- 답변 문장은 엔진이 만들지 않습니다. 백엔드가 결과 표로 짧은 문장을 만듭니다(#66).
- DB 접속 정보는 엔진 설정(`nl2sql_core.config.Settings`)이 읽습니다. 접속 대기 처리도 엔진 한 곳에서 하고, 백엔드는 대기 시간 값(`QUERY_SERVICE_DB_CONNECT_TIMEOUT`, 기본 5초)만 넘깁니다(#67).
- 실행 방법은 [agent/README.md](https://github.com/p-project-team4/insurance-agent/blob/develop/agent/README.md)를 봅니다.

## 6. 테스트 및 성능 검증 결과

**단위·통합 테스트:** `cd agent && pytest` → **635개 통과** (develop 기준, DB 통합 테스트 포함)

| 테스트 파일 | 다루는 것 |
| --- | --- |
| `test_preprocess.py`, `test_schema.py` | 전처리 변환, 원본과 비교 검사, 잘못된 값이면 전체 중단 |
| `test_load.py` | 적재 검사(해시·건수·합계), 실패 시 아무것도 남지 않음, `--replace` |
| `test_compiler.py` | IR → SQL, 허용 목록 밖 거부, 대상자·권한 조건, 중복 없는 집계 |
| `test_precheck.py` | 실행 전 검사 4가지 |
| `test_executor.py` | 읽기 전용, 시간 제한, 행 수 상한, 접속 대기 제한 |
| `test_run.py` | 엔진 입구 흐름, 기간 밖 ABSTAIN, "기록 없음"과 "0" 구분 |
| `test_scenarios.py` + `scenarios.py` | 정답을 아는 가상 사례 14개 (다중 지급, 환수 음수, 0원, 피해자 없음, 여러 종류) |
| `integration/` | 실제 PostgreSQL에서 계정 권한(읽기 전용 계정은 쓰기·DDL 불가), DDL, 적재, 컴파일한 SQL과 엔진 실행 |

**실행 확인**

| 환경 | 확인한 것 | 결과 |
| --- | --- | --- |
| 실제 모의DB + 백엔드 + Claude 해석기 | 시연 질문(청구·사고 건수, 지급액 합계, 이어 묻기, 기간 밖)의 엔진 답을 미리 계산한 정답과 대조 | 답변한 사례 모두 정답과 일치 |
| 같은 환경, 감사 로그 | 엔진 단계 처리 시간 (로컬, 질문 몇 개 기준) | 대략 수십 ms. 전체 응답 시간은 대부분 LLM 해석이 차지 |
| 정량 비교 (B0·B1·B2) | [최종 성능 검증 결과](https://github.com/p-project-team4/insurance-agent/wiki/%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EA%B2%80%EC%A6%9D-%EA%B2%B0%EA%B3%BC) 참고 | - |

**실행 중 찾아 이슈로 남긴 것:** 생각하는 모델에서 해석기 응답이 출력 한도에 걸려 잘리는 문제(#78, #80으로 해결), 이어 묻기에서 역할이 사라질 수 있는 문제(#75), 해석 과정 로그 부족(#79).

## 7. 한계점 및 향후 개선 방향

- **지표가 6개뿐입니다.** 면책 건수, 환수 포함/차감 지급액 등은 아직 없습니다(#56). 시맨틱 레이어 YAML에도 같은 지표를 반영해야 합니다.
- **계약·담보 테이블은 적재만 하고 조회에는 아직 쓰지 않습니다.** "가입 직후 사고" 같은 질문에 필요한 계약 시작월 기준(`contract_start_month`)은 지원하지 않습니다.
- **네트워크 분석은 할 수 없습니다.** 데이터에 차량·병원·정비업체 식별자가 없습니다.
- **날짜는 월 단위뿐입니다.** 원본이 YYYYMM이라 "며칠 만에"는 답할 수 없습니다.
- **결과 검증은 백엔드 몫입니다.** 엔진 쪽 추가 검증(타입, 기준 시점, 중복 집계 징후)은 하지 못했습니다.
- **골든 테스트(IR 20개 → 정답)는 작성했지만 아직 저장소에 올리지 않았습니다.**
- **조회 최적화는 기본 인덱스(대상자 번호, 사고·지급월, 사고·청구 번호)까지만 했습니다.** 실행 계획 분석이나 지표 마트(미리 집계한 표)는 하지 않았습니다.

## 8. 관련 PR, Issue 및 참고 자료

| PR | 내용 |
| --- | --- |
| [#6](https://github.com/p-project-team4/insurance-agent/pull/6) | `agent/` 모듈 뼈대, Docker PostgreSQL, 관리자·읽기 전용 계정 분리 |
| [#17](https://github.com/p-project-team4/insurance-agent/pull/17) | 모의DB 전처리(원본 8개 → 10개)와 한 트랜잭션 적재 |
| [#21](https://github.com/p-project-team4/insurance-agent/pull/21) | Query IR → SQL 컴파일러, 엔진 결과 형식 초안 |
| [#33](https://github.com/p-project-team4/insurance-agent/pull/33) | 실행 전 검사, 읽기 전용 실행기, 엔진 입구 `run` |
| [#49](https://github.com/p-project-team4/insurance-agent/pull/49) | 집계에서 "기록 없음"과 "실제 0원" 구분 (#46) |
| [#59](https://github.com/p-project-team4/insurance-agent/pull/59) | 엔진 기본 실행기 DB 접속 대기 시간 제한 (#55) |
| [#63](https://github.com/p-project-team4/insurance-agent/pull/63) | 지급·부지급 건수 지표와 보험종류 차원 추가 (#56) |

| Issue | 내용 |
| --- | --- |
| [#56](https://github.com/p-project-team4/insurance-agent/issues/56) | 엔진 지표 늘리기 (진행 중) |
| [#75](https://github.com/p-project-team4/insurance-agent/issues/75) | 이어 묻기에서 역할이 Judge 재질문 뒤에 사라질 수 있음 |
| [#78](https://github.com/p-project-team4/insurance-agent/issues/78) | 생각하는 모델에서 해석기 응답이 잘려 답 보류됨 (#80으로 해결) |
| [#79](https://github.com/p-project-team4/insurance-agent/issues/79) | 해석 과정 로그: LLM 출력·시맨틱 레이어 판단 이유 남기기 |

- 코드와 실행 방법: [agent/README.md](https://github.com/p-project-team4/insurance-agent/blob/develop/agent/README.md)
- 데이터 문서: [docs/preprocessing.md](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/preprocessing.md) · [docs/erd.md](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/erd.md)
- 관련 위키: [[아키텍처]] · [[API 명세]] · [처리 상태 판정 기준](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/status-criteria.md) · [[개발 환경 세팅]]
