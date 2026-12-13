# LLM Judge

**담당자** 이다영 · 코드 `backend/src/query_service/judge/`

[공통 기술 문서 작성 템플릿](https://github.com/p-project-team4/insurance-agent/wiki/%EA%B3%B5%ED%86%B5-%EA%B8%B0%EC%88%A0-%EB%AC%B8%EC%84%9C-%EC%9E%91%EC%84%B1-%ED%85%9C%ED%94%8C%EB%A6%BF)

> 이 문서에 나오는 대상자("A"), 날짜, 질문 예시는 모두 이해를 돕기 위한 **가상 값**입니다.

## 1. 모듈 개요 및 역할

LLM Judge는 **SQL을 실행하기 전에, 질문 해석 결과가 질문의 뜻과 같은지 한 번 더 확인하는 검사기**입니다.

시맨틱 레이어는 질문을 **Query IR**(질문을 지표·역할·기간 같은 정해진 칸에 담은 조회 요청서)로 바꿉니다. 그런데 이 해석이 형식은 맞아도 뜻이 틀릴 수 있습니다. 예를 들면 다음과 같습니다.

| 질문 (가상) | 잘못된 해석 | 형식 검사로 잡히나? |
| --- | --- | --- |
| "A가 **피해자로** 2019년에 당한 사고는 몇 건이야?" | 역할 칸이 비어 있음 (모든 역할로 셈) | 잡히지 않음. 역할 칸은 비어 있어도 되는 칸입니다. |
| "A의 2019년 **보험금 청구**는 몇 건이야?" | 사고 건수를 고름 | 잡히지 않음. 사고 건수도 있는 지표입니다. |

이런 오류는 **질문과 IR을 나란히 놓고 비교해야만** 보입니다. Judge가 이 비교를 맡습니다.

| 판정 | 뜻 | 그다음 |
| --- | --- | --- |
| `PASS` | 해석이 질문과 같다 | 엔진으로 가서 SQL을 만들고 실행 |
| `RETRY` | 질문 뜻은 분명한데 해석이 다르다 | 이유를 붙여 해석을 다시 시킴 (전체 재해석 한도 2번 안에서) |
| `CLARIFY` | 질문 자체가 두 가지 이상으로 읽힌다 | 사용자에게 선택지를 주고 되물음 |
| 판정 실패 | Claude 응답이 형식에 맞지 않거나 잘림·거절됨, 또는 보낼 내용에 개인정보로 보이는 값이 있음 | 답을 보류 (`ABSTAIN_JUDGE_FAILED`) |
| API 오류 | 연결 오류·시간 초과 등 | 판정 실패로 바꾸지 않고 그대로 올려서 API가 `ERROR`로 응답 |

**이 모듈이 하지 않는 것:** SQL 작성, 답변 문장 작성, 사기 여부 판단. Judge는 해석이 맞는지만 봅니다. **실행 결과(행·금액)는 받지 않습니다.**

## 2. 설계 배경 및 기술적 의사결정

원칙은 **"검사하지 못했으면 통과시키지 않는다"**입니다. 틀린 숫자가 조사 담당자에게 가는 것보다 답을 보류하는 편이 덜 위험하기 때문입니다.

| 결정 | 이유 (안 하면 생기는 문제) | 구현 |
| --- | --- | --- |
| SQL을 **만들기 전에** 검사한다 (12/3 팀 결정) | 실행 뒤에 검사하면 틀린 조회가 이미 DB까지 갑니다. 결과 행을 LLM에 보내야 하는 문제도 생깁니다. | 그래프에서 `interpret → judge → engine` 위치 |
| 질문과 IR만 보낸다 | 데이터 행 원본은 LLM에 보내지 않는 것이 프로젝트 규칙입니다. | `JudgeRequest`에 실행 결과를 담는 칸 자체가 없음 |
| 조사 대상 ID는 보내지 않는다 | 판정에 필요 없는 개인 식별값입니다. | IR에서 `subject`를 빼고 보냄. 질문 속 대상 언급도 가림 (`redact_target_mentions`) |
| 판정 형식을 스키마로 고정 | 자유 문장으로 받으면 코드가 판정을 읽을 수 없습니다. | Structured Outputs(응답을 JSON 스키마에 맞추게 하는 기능)로 `JudgeVerdict` 형식 강제 |
| 판정 형식의 앞뒤 검사 | "RETRY인데 오류 종류가 없음" 같은 앞뒤 안 맞는 응답이 올 수 있습니다. | `JudgeVerdict` 검증기. 어긋나면 한 번 더 부르고, 그래도 어긋나면 판정 실패 |
| 판정 실패는 보류로 처리 | 검사를 못 한 해석을 통과시키면 Judge를 둔 의미가 없습니다. | `ABSTAIN_JUDGE_FAILED` |
| 켜고 끌 수 있게 | Judge가 있을 때와 없을 때를 같은 코드로 비교해야 합니다 (B1/B2). | 환경변수 `QUERY_SERVICE_JUDGE=off`(B1) / `claude`(B2) |
| 프롬프트로 안 풀리는 문제는 코드 규칙으로 | 프롬프트를 고쳤더니 다른 맞는 해석까지 막혔습니다 (#72, 6절). | 판정 뒤에 정해진 규칙 2개 적용 (`decision.apply_rules`) |
| 모의 데이터 전용 환경에서만 Claude 사용 | 외부 API로 질문이 나가므로 실제 데이터 환경에서는 쓰면 안 됩니다. | `mock_data_only=True`가 아니면 생성 자체를 거부. 해석기도 Claude일 때만 켤 수 있음 |

**Judge가 찾는 오류 5종**

| 오류 종류 | 뜻 | 가상 예시 |
| --- | --- | --- |
| `FILTER_MISSING` | 질문이 요구한 조건이 IR에 없음 | "피해자로 당한 사고"인데 역할 칸이 비어 있음 |
| `EXTRA_CONDITION` | 질문에 없는 조건이 IR에 들어감 | "A의 2019년 사고"인데 역할이 피해자로 좁혀짐 |
| `METRIC_CONFUSION` | 질문과 다른 지표를 고름 | "청구 건수"인데 사고 건수를 고름 |
| `TIME_BASIS_CONFUSION` | 기간 기준(사고월·지급월·계약 시작월)이 질문과 다름 | "2019년에 **지급된** 보험금"인데 사고월 기준으로 셈 |
| `AGGREGATION_ERROR` | 집계 단위나 나누는 기준이 다름 | "월별로 보여줘"인데 나누는 기준이 없음 |

## 3. 아키텍처 및 처리 흐름

```mermaid
flowchart LR
    I["interpret<br/>시맨틱 레이어가 Query IR 생성"] -->|"Judge 켬 (B2)"| J["judge 노드"]
    I -.->|"Judge 끔 (B1)"| E["engine<br/>SQL 생성·실행"]
    J --> C["① claude.py<br/>Claude에 질문 + IR 전송<br/>→ JudgeVerdict"]
    C --> D["② decision.decide<br/>판정 → 그래프 동작"]
    D --> R["③ decision.apply_rules<br/>코드 규칙 2개"]
    R -->|PASS| E
    R -->|"CLARIFY"| Q(["CLARIFY_AMBIGUOUS_IR<br/>선택지와 함께 되묻기"])
    R -->|"판정 실패"| A(["ABSTAIN_JUDGE_FAILED"])
    R -->|RETRY| T["retry<br/>이유를 feedback으로 전달"]
    T -.->|"한도 안: 재해석"| I
    T -->|"한도 초과"| A
```

한 번의 판정은 다음 순서로 진행됩니다.

1. **입력 만들기** (`graph/nodes.py`의 judge 노드): 현재 질문, 해석된 IR, 이전 턴에서 답한 IR(`previous_ir`)을 모읍니다. 사용자가 되묻기에 답한 턴이면, 원 질문과 사용자 답변(`confirmed_context`)도 함께 넣습니다.
2. **Claude 호출** (`claude.py`): system 프롬프트(검사 지침 + 보험 카탈로그 정의)와 입력 JSON을 보냅니다. IR의 대상 ID는 빼고, 질문 속 대상 언급은 가려서 보냅니다.
3. **형식 확인**: 응답이 끝까지 오지 않았거나(잘림·거절) 글이 없으면 판정 실패입니다. 형식 규칙에 어긋나면 같은 입력으로 **한 번 더** 부르고, 그래도 어긋나면 판정 실패입니다. API 연결 오류·시간 초과는 판정 실패로 바꾸지 않고 그대로 올려서 API가 `ERROR`로 응답합니다.
4. **판정 변환** (`decide`): 판정을 그래프 동작(PASS / RETRY / CLARIFY / ABSTAIN)으로 바꿉니다.
5. **코드 규칙** (`apply_rules`): 정해진 두 규칙으로 판정을 보정합니다 (4절).
6. **기록**: 감사 로그에 판정한 IR, 동작, 오류 종류, 규칙이 판정을 바꿨는지(`override`)를 남깁니다. Judge가 쓴 이유 문장은 질문을 그대로 옮길 수 있어서 로그에 남기지 않습니다.

**재해석 한도:** RETRY는 Judge의 이유 문장을 해석기에 feedback으로 넘기고 다시 해석시킵니다. 재해석 한도(최대 2번, 처음 포함 3번 실행)는 해석 실패·실행 전 검사·결과 검증과 함께 쓰는 전체 한도입니다. 그래서 앞에서 다른 이유로 재해석했다면 Judge가 쓸 수 있는 횟수가 줄어듭니다. 한도를 넘었을 때 마지막 실패가 Judge면 `ABSTAIN_JUDGE_FAILED`로 끝납니다.

## 4. 주요 구현 내용

| 파일 | 하는 일 |
| --- | --- |
| `judge/models.py` | 입력 `JudgeRequest`와 판정 형식 `JudgeVerdict`, 오류 종류 5개 |
| `judge/prompt.py` | system 프롬프트 (검사 지침 + 카탈로그 논리 정의) |
| `judge/claude.py` | Claude 호출, 개인정보 확인, 형식 오류 재호출 |
| `judge/decision.py` | 판정 → 그래프 동작 변환, 코드 규칙 2개, 그래프가 부르는 입구 `JudgeService` |
| `judge/smoke.py` | 실제 Claude로 가상 사례를 넣어 보는 측정 도구 |
| `graph/nodes.py`의 `judge` | 그래프 노드. 판정 결과를 상태·로그·재해석으로 연결 |
| `wiring.py` | 환경변수로 Judge를 켜고 끄기 |

### 4.1 판정 형식 (`JudgeVerdict`)

```json
{
  "verdict": "RETRY",
  "error_types": ["METRIC_CONFUSION"],
  "reason": "질문은 청구 건수를 묻는데 사고 건수를 골랐습니다.",
  "clarify_options": []
}
```

형식에는 앞뒤가 맞아야 하는 규칙이 있습니다. 어기면 검증 오류가 납니다.

- `PASS`면 오류 종류가 없어야 합니다.
- `RETRY`면 오류 종류가 하나 이상 있어야 합니다.
- `CLARIFY`면 서로 다른 선택지가 2개 이상 있어야 합니다. 같은 선택지가 두 번 오면 사용자가 고를 수 없기 때문입니다.
- 선택지는 `CLARIFY`에서만 씁니다.

### 4.2 프롬프트 (V4)

프롬프트는 **두 방향으로** 검사하게 합니다.

- **검사 1 (질문 → IR):** 질문이 요구한 지표·역할·기간·기간 기준·나누는 기준이 IR에 다 들어 있나? 빠졌으면 `FILTER_MISSING` 등.
- **검사 2 (IR → 질문):** IR에 채워진 값마다 근거가 있나? 근거로 인정하는 것은 세 가지입니다. 질문의 표현, 이전 턴에서 이어받은 값, 카탈로그의 기본 규칙(예: 기간 기준을 말하지 않으면 지표의 기본 기준을 씀). 셋 다 없으면 `EXTRA_CONDITION`입니다.
  - 지표는 IR을 보기 전에 질문 표현만으로 먼저 고르게 합니다. 표현이 두 지표에 똑같이 해당하면("건수"만 물음) IR이 하나를 골랐어도 근거가 없는 것이므로 `CLARIFY`를 내도록 지시했습니다. 하지만 실제로는 대부분 통과시킵니다 (7절).

카탈로그는 출처(sources)를 뺀 **논리 정의만** 넣습니다. 프롬프트는 V0부터 V4까지 다듬었습니다. 가상 사례 8개의 판정 일치는 V0 6/8에서 V1 7/8로 올랐고, V2~V4는 오류 종류 선택을 고치려 했지만 7/8 그대로였습니다 (대부분 1번씩 잰 값, 자세한 변경 이력은 `prompt.py` 맨 위 주석). 같은 8개를 5번씩 넣었을 때 V4의 판정 일치는 40번 중 34번입니다 (6.2절의 실험 문서).

### 4.3 코드 규칙 2개 (#72, PR #84)

Judge(LLM)의 판정 뒤에 정해진 규칙을 코드로 적용합니다. 프롬프트는 바꾸지 않았습니다.

**규칙 1. 근거 없는 나누는 기준 → RETRY로 바꿈**

- 조건: IR에 나누는 기준(`group_by`)이 있는데, 질문에 나눠 달라는 표현(`별`, `마다`, `추이`, `매월` 등)이 없고, 이전 턴에서 이어받은 것도 아닐 때.
- 동작: Judge가 `PASS`를 냈어도 `RETRY`(`EXTRA_CONDITION`)로 바꿉니다.
- 이유: "2019년 사고는 몇 건이야?"에 월별 나눔을 붙인 해석을 Judge가 8번 모두 통과시켰습니다.

```text
질문: A의 2019년 사고는 몇 건이야?
IR:   사고 건수, 2019-01~2019-12, group_by=사고월   ← 질문에 "월별"이 없음
Judge: PASS  →  규칙 1: RETRY (EXTRA_CONDITION)
```

**규칙 2. 대안이 없는 기간 기준 RETRY → PASS로 바꿈**

- 조건 (모두 맞아야 함):
  - Judge가 기간 기준만 문제 삼았다 (오류 종류가 `TIME_BASIS_CONFUSION` 하나).
  - IR의 지표가 카탈로그에서 기간 기준을 하나만 허용하고(지금은 청구 건수, 사고 건수), IR이 그 기준을 쓴다.
  - IR의 기간 값이 질문에 적힌 기간과 같다는 것을 코드로 확인했다.
  - 질문에 "접수", "청구한", "기준" 같은 기준을 밝히는 표현이 없다.
- 동작: `PASS`로 바꾸고, 답의 근거에 "보험금 청구 건수는 사고발생월 기준으로만 집계할 수 있어 사고발생월 기준으로 조회했습니다." 같은 안내를 붙입니다.
- 이유: Judge가 "2018년 9월 보험금 청구는 몇 건이야?"를 "9월에 **청구한**"으로 읽고 막았습니다. 그런데 청구 건수는 사고발생월로만 셀 수 있어서, 다시 해석시켜도 다른 답이 나올 수 없습니다. 결국 맞는 해석이 되묻기로 끝났습니다.

**기간 값 확인을 넣은 이유:** Judge의 오류 종류에는 "기간 값이 틀림"이 없어서, 달이 틀린 해석("9월"인데 10월로 셈)도 `TIME_BASIS_CONFUSION`으로 분류합니다. 기간 값 확인 없이 규칙 2를 적용했더니 오류 주입 실험에서 틀린 답이 22번 나왔습니다(12/7 측정은 3번). 늘어난 18번은 모두 달이 틀린 해석이었습니다. 그래서 코드가 확실히 읽을 수 있는 기간("2019년", "2018년 9월", "…부터 …까지")만 인정하고, "작년", "최근 3개월", "2018-10"처럼 읽지 못하는 표현이 남아 있으면 규칙을 적용하지 않습니다.

규칙이 판정을 바꾸면 감사 로그에 `override`(`GROUP_BY_WITHOUT_REQUEST` 또는 `SINGLE_TIME_BASIS`)가 남습니다.

### 4.4 개인정보 보호

- IR에서 `role`, `metrics`, `dimensions`, `group_by`, `period`만 보냅니다. `subject`(조사 대상 ID)는 보내지 않습니다.
- 질문과 되묻기 답변 속 대상 언급을 턴에 상관없이 가립니다. 해석기와 같은 `redact_target_mentions`를 씁니다.
- 보낼 내용에 개인정보로 보이는 값이 있으면(`contains_private_value`) 호출하지 않고 판정 실패로 처리합니다.

## 5. 모듈 간 인터페이스 및 연동 방식

| 연결 대상 | 방식 | 주고받는 것 |
| --- | --- | --- |
| 백엔드 그래프 | `JudgeService.check(question, query_ir, previous_ir, confirmed_context=...)` | → `JudgeDecision` (action, reason_code, failure_code, message, clarify_options, error_types, applied_rules, override) |
| 시맨틱 레이어 | 같은 보험 카탈로그(`INSURANCE_CATALOG`)를 읽음. RETRY 이유는 `SemanticRequest.feedback`으로 전달 | 카탈로그 정의, 재해석 이유 |
| Claude API | `anthropic` SDK `messages.create` + Structured Outputs | 질문·IR JSON → `JudgeVerdict` JSON |
| 응답 | `CLARIFY_AMBIGUOUS_IR`, `ABSTAIN_JUDGE_FAILED` 사유 코드 | `docs/status-criteria.md`에 정의 |

**`JudgeDecision.action`에 따른 그래프 처리**

| action | 그래프 처리 |
| --- | --- |
| `PASS` | engine으로 진행. 규칙 2의 안내 문구가 있으면 답의 근거(`applied_rules`)에 붙임 |
| `RETRY` | `failure`(stage=judge, code=`JUDGE_<오류 종류>`)를 남기고 재해석. 한도를 넘으면 `ABSTAIN_JUDGE_FAILED` |
| `CLARIFY` | 엔진을 부르지 않고 `CLARIFY_AMBIGUOUS_IR`과 선택지로 응답. 확정 안 된 IR은 응답에서 비움 |
| `ABSTAIN` | 엔진을 부르지 않고 `ABSTAIN_JUDGE_FAILED`로 응답 |

**켜는 방법 (환경변수)**

| 변수 | 값 |
| --- | --- |
| `QUERY_SERVICE_JUDGE` | `off`(기본, B1) / `claude`(B2) |
| `QUERY_SERVICE_JUDGE_MODEL` | Judge 모델. 없으면 `QUERY_SERVICE_CLAUDE_MODEL` → `ANTHROPIC_MODEL` 순서로 찾고, 셋 다 없으면 시작할 때 오류 |
| `QUERY_SERVICE_INTERPRETER` | `claude`여야 함. 해석기는 로컬인데 Judge만 질문을 밖으로 보내는 조합을 막기 위해서입니다. |
| `QUERY_SERVICE_MOCK_DATA_ONLY` | `true`여야 함 |

## 6. 테스트 및 성능 검증 결과

### 6.1 자동 테스트 (API 키 없이 실행)

가짜 Judge 함수를 넣어 결과가 항상 같게 나옵니다.

| 파일 | 테스트 함수 수 | 확인하는 것 |
| --- | ---: | --- |
| `backend/tests/test_judge.py` | 36 | 판정 형식 규칙, 판정 변환, 코드 규칙 2개, 기간 읽기, 개인정보 차단, 대상 언급 가리기, 형식 오류 재호출 |
| `backend/tests/test_judge_graph.py` | 20 | 그래프 연결 (PASS·RETRY·CLARIFY·ABSTAIN 분기, 재해석 한도, 로그 기록) |
| `backend/tests/test_judge_smoke.py` | 18 | smoke 도구의 집계·기록, 오류 사례 IR이 형식상으로는 문제없는지 |

### 6.2 실제 Claude 측정 (#72, `claude-haiku-4-5`)

자세한 측정 계획과 원자료 위치는 [`docs/experiments/judge-time-basis.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/experiments/judge-time-basis.md)에 있습니다. 측정 전에 통과 기준을 먼저 정하고 쟀습니다.

**프롬프트 수정 시도: 채택하지 않음**

| | 수정 전 (V4) | 판정 순서만 바꿈 | 순서 + 기간 규칙 |
| --- | ---: | ---: | ---: |
| 원래 문제 "N월 보험금 청구" 통과 (11월 문장 / a09, 각 10번 중) | 6 / 5 | 4 / 3 | 5 / 4 |
| 맞는 해석을 잘못 막음 (70번 중) | 3 | 14 | 13 |
| 틀린 해석을 놓침 (50번 중) | 0 | 0 | 0 |
| 평균 시간 | 2.06초 | 4.02초 | 4.01초 |

측정 전에 "원래 문제 문장은 10번 중 9번 이상 통과", "맞는 해석을 막는 횟수는 5번 이하" 등 기준 5개를 정했습니다. 두 수정안 모두 원래 문제를 풀지 못했고 맞는 해석을 더 많이 막아서, 프롬프트는 V4로 두고 4.3절의 코드 규칙으로 풀었습니다.

**코드 규칙과 형식 오류 재호출 적용 결과 (오류 주입)**

오류 주입은 일부러 틀린 해석을 만들어 넣고 Judge가 잡는지 보는 실험입니다.

| 측정 | 수정 전 (12/7) | 규칙 2개 | 규칙 2개 + 형식 오류 재호출 |
| --- | ---: | ---: | ---: |
| 틀린 해석 102번: 틀린 답이 나감 | 3 | 0 | **0** |
| 틀린 해석 102번: 맞는 답으로 고쳐짐 | 96 | 97 | **102** |
| 틀린 해석 102번: 되묻거나 보류 | 3 | 5 | **0** |
| 올바른 해석 36번: 맞는 답 | 36 | 36 | 36 |

**그 밖의 측정**

| 측정 | 수정 전 | 수정 후 |
| --- | ---: | ---: |
| 실제 시스템: "2018년 9월 보험금 청구는 몇 건이야?" 10번 중 맞는 답 | 7 | **10** |
| Judge만 따로: 통과해야 하는 사례 120번 중 통과 | 103 | **120** |
| Judge만 따로: 잡아야 하는 사례 120번 중 놓침 | 11 | 11 |

- "Judge만 따로" 두 줄은 같은 측정에서 Judge의 판정 그대로(수정 전)와 코드 규칙을 적용한 뒤(수정 후)를 비교한 것입니다.
- 놓친 11번은 코드 규칙과 관계없습니다. 10번은 모호한 질문("A의 2019년 건수 알려줘", 기대 `CLARIFY`)을 통과시킨 것이고, 1번은 질문에 없는 역할이 붙은 해석을 통과시킨 것입니다 (7절).
- 오류 주입은 사례마다 3번, 실제 시스템은 질문마다 10번 돌렸습니다. 0번은 이 횟수 안에서 나온 값입니다.
- 평가 질문 30개를 B1·B2로 3번씩 돌린 결과(같은 실험 문서, 코드 규칙을 넣은 코드)는 B1이 틀린 답 1번, B2가 0번이었고, 불필요한 거절은 둘 다 0번이었습니다. B2가 막은 것은 해석기가 기간 기준을 지급월로 잘못 잡은 경우였고, 재해석 뒤 맞는 답이 나갔습니다.
- Agent & Backend 6절의 12/9 비교(B2 맞는 답 42/45, 불필요한 거절 3건)는 별도로 돌린 실행이라 위 숫자와 다릅니다.
- Judge를 켜면 평균 응답 시간이 1~2초 늘어납니다 (이 실험에서 2.15초 → 3.37초, Agent & Backend의 12/9 비교에서 2.12초 → 3.98초).
- 측정한 뒤 PR #84 리뷰에서 규칙 2의 기간 확인을 좁혔습니다(`69d649f`). Claude를 다시 부르지는 않았고, 저장해 둔 판정 240개에 새 코드를 다시 적용해서 최종 결과가 바뀌지 않은 것을 확인했습니다.

B0·B1·B2 전체 비교는 [Agent & Backend](https://github.com/p-project-team4/insurance-agent/wiki/Agent-%26-Backend) 6절과 [최종 성능 검증 결과](https://github.com/p-project-team4/insurance-agent/wiki/%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EA%B2%80%EC%A6%9D-%EA%B2%B0%EA%B3%BC)를 참고하세요.

### 6.3 직접 돌려 보기

```bash
cd backend
pip install -e "../semantic_layer[claude]"
export ANTHROPIC_API_KEY=...   # 키는 코드나 문서에 적지 않습니다
python -m query_service.judge.smoke --model claude-haiku-4-5
python -m query_service.judge.smoke --model claude-haiku-4-5 --cases time_basis --repeats 10 --workers 4 --out results/judge.json
```

`--repeats`로 같은 사례를 여러 번 넣으면 사례별 판정 분포, 오탐(맞는 해석을 막음)·미탐(틀린 해석을 놓침), 평균 시간과 토큰 수를 보여 줍니다. 실제 API를 부르므로 호출 수(사례 수 × 반복 수, 형식 오류 시 최대 2배)를 먼저 확인하세요.

## 7. 한계점 및 향후 개선 방향

- **"건수"만 묻는 모호한 질문을 Judge가 되묻지 못합니다.** "A의 2019년 건수 알려줘"처럼 사고인지 청구인지 밝히지 않은 질문을 Judge는 대부분 통과시킵니다. 지금은 해석기가 먼저 되물어서 평가에서는 문제가 되지 않았습니다.
- **오류 종류를 가끔 다르게 고릅니다.** 질문이 요구한 역할이 빠진 경우, 판정(RETRY)은 맞지만 오류 종류를 `FILTER_MISSING` 대신 `EXTRA_CONDITION`으로 고르는 일이 있습니다. 재해석에는 이유 문장이 넘어가므로 동작에는 영향이 작습니다.
- **같은 입력에도 판정이 달라질 수 있습니다.** temperature를 지정하지 않았습니다. 형식 오류 재호출과 코드 규칙으로 흔들림을 줄였지만 없애지는 못합니다. temperature를 고정하고 다시 재 보는 것이 다음 단계입니다.
- **코드 규칙은 평가 질문을 보고 만들었습니다.** 그래서 해당 평가 질문의 B2 결과는 독립적인 검증이 아닙니다. 평가에 없는 비슷한 문장으로 Judge만 따로 재서 같은 결과를 확인했지만, 실제 시스템으로는 재지 않았습니다.
- **규칙 2는 Judge가 막은 해석을 통과시킵니다.** 사용자가 접수 시점을 뜻했는데 표현이 목록에 없으면, 안내 문구와 함께 사고월 기준 답이 나갈 수 있습니다.
- **규칙 1은 목록에 없는 말로 나눠 달라고 하면** 맞는 해석을 한 번 재해석시킵니다. 평가 질문에서는 없었습니다.
- **규칙 1의 표현 목록에 한 글자 `별`이 있습니다.** 그래서 "특별히", "별도로", "개별"처럼 다른 낱말에 들어간 `별`도 나눠 달라는 표현으로 봅니다. 이런 질문에서는 근거 없는 group_by가 있어도 규칙 1이 걸리지 않고 Judge의 판정을 그대로 씁니다. "비교", "단위"도 같습니다.
- **규칙 2는 질문에 기간 말고 다른 숫자(대상자 번호 등)가 있거나, "2020년 1분기"·"작년"처럼 코드가 읽지 못하는 기간이 있으면 걸리지 않습니다.** 이때는 규칙이 없을 때와 결과가 같습니다.
- **6.2절의 측정은 질문 속 대상 언급 가리기를 고치기 전에 쟀습니다.** 평가 질문 중 Judge까지 가는 질문에는 대상 ID가 없어서 Judge 입력이 같습니다. Judge만 따로 잰 smoke 사례는 대상이 `A`라서, 수정 후에는 "A의 …"가 "선택한 조사 대상의 …"로 바뀌어 전달되며, 이 조건으로는 다시 재지 않았습니다.
- **모델 하나로만 쟀습니다** (`claude-haiku-4-5`). 모델을 바꾸면 다시 재야 합니다. 실제 운영(망분리)에서는 내부망 LLM으로 바꿔 끼워야 하며, `Judge` 타입(입력 → 판정 함수)만 맞추면 교체할 수 있습니다.
- **열린 이슈:** [#75](https://github.com/p-project-team4/insurance-agent/issues/75) 이어 묻기에서 사용자가 말한 역할이 Judge 재질문 뒤에 사라질 수 있음. Judge가 `CLARIFY`와 함께 `FILTER_MISSING`·`EXTRA_CONDITION`을 내면 judge 노드(`graph/nodes.py`)가 되묻기 중인 조건에서 `role`을 지우는데, 이것이 원인 후보입니다 (확인 필요).

## 8. 관련 PR, Issue 및 참고 자료

**Issue**

- [#26](https://github.com/p-project-team4/insurance-agent/issues/26) LLM Judge: SQL 생성 전 Query IR 의미 검증 (기능 이슈)
- [#28](https://github.com/p-project-team4/insurance-agent/issues/28) 평가 하네스: B0·B1·B2 비교 지표 계산
- [#72](https://github.com/p-project-team4/insurance-agent/issues/72) 정상 청구 건수의 사고월 기준을 Judge가 거절하는 사례
- [#75](https://github.com/p-project-team4/insurance-agent/issues/75) 이어 묻기에서 역할이 Judge 재질문 뒤에 사라질 수 있음 (열림)

**PR**

- [#34](https://github.com/p-project-team4/insurance-agent/pull/34) LLM Judge 판정 모듈 추가 (이다영)
- [#52](https://github.com/p-project-team4/insurance-agent/pull/52) LLM Judge를 그래프에 연결 (interpret → judge → engine)
- [#84](https://github.com/p-project-team4/insurance-agent/pull/84) Judge 판정 뒤에 코드 규칙 적용 (이다영)

**참고 자료**

- [`docs/experiments/judge-time-basis.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/experiments/judge-time-basis.md): #72 측정 계획과 결과
- [`docs/status-criteria.md`](https://github.com/p-project-team4/insurance-agent/blob/develop/docs/status-criteria.md): 처리 상태와 사유 코드 정의
