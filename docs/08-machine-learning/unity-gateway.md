# Unity Gateway

> 기준일: 2026-12-21 · 근거: 공식 문서 · 수준: 300

Unity Gateway는 Unity Catalog 위에서 모델, 모델 제공자 서비스, MCP 서버, 에이전트 도구의 **런타임 호출** 을 관리하는 엔터프라이즈 AI 거버넌스 계층입니다. 접근 제어, 트래픽 한도, 가드레일(서비스 정책), 사용량 추적을 한 체계로 묶습니다. 문서는 Unity Gateway를 "엔터프라이즈 AI 거버넌스 솔루션"이라고 소개하며, 2026-08-04에 일반 공개(GA)되었다고 릴리즈 노트가 밝힙니다.

> **참고** 문서 안에는 두 체계가 공존합니다. 이 페이지의 주인공은 **Unity Gateway**(새 경험)입니다. 서빙 엔드포인트 설정 화면의 **AI Gateway(legacy)** 는 별도 기능이며, 아래 "레거시 AI Gateway" 절에서 따로 다룹니다. 랜딩 메뉴와 URL 경로에 남은 "AI Gateway"는 이 두 가지를 함께 가리키는 것으로 보이지만, 문서가 그렇게 명시하지는 않습니다.

## 왜 필요한가

| 운영 중 생기는 문제 | Unity Gateway의 대응 (문서 원문 기준) |
|---|---|
| 특정 사용자나 팀이 토큰과 요청을 과도하게 쓴다 | 서비스·사용자·사용자 그룹 단위 한도 (QPM, TPM) |
| 누가 어떤 모델과 도구를 호출했는지 알 수 없다 | `system.ai_gateway.usage` 시스템 테이블과 사용량 대시보드 |
| 민감 정보가 요청이나 응답에 섞인다 | `detect_sensitive_data` 정책으로 탐지하고 차단 또는 마스킹 |
| MCP 도구 호출이 탈옥이나 프롬프트 인젝션에 노출된다 | `block_jailbreak` 정책 (Beta) |
| 정책 시스템이 죽으면 어떻게 되는지 불분명하다 | 평가 실패는 DENY로 처리 (fail closed) |

## 구성 요소와 상태

![Unity Gateway 화면의 모델 목록](../assets/shots/ai-gateway.png)

*그림 — Unity Gateway 화면의 모델 목록. 예제 데이터이며 이름·카탈로그 이름 같은 식별 정보는 가렸습니다. 화면은 2026년 10월 기준입니다.*

릴리즈 노트 기준 상태 라벨과 기능 위치를 함께 정리합니다. 개요 페이지 본문에는 상태 라벨이 없으므로, 아래 상태는 모두 릴리즈 노트 항목의 날짜를 씁니다.

| 기능 | 문서 위치 | 상태 (릴리즈 노트) |
|---|---|---|
| Unity Gateway 전체 | 제품 | GA (2026-08-04) |
| 한도 (rate limit) | 트래픽 관리 > Apply rate limits | 표기 없음 |
| 사용량 추적 | 모니터링 > Monitor usage | 기본 켜짐 (2026-07-17) |
| 사용량 대시보드 v1.0 | 모니터링 | 표기 없음 (2026-10-27) |
| 세션 메타데이터·토큰 상세 | 모니터링 | Public Preview (2026-09-27) |
| 서비스 정책 (Service policies) | 가드레일 | Beta (2026-08-04 항목 "여전히 Beta") |
| 민감 데이터 탐지 | 가드레일 | Beta (2026-08-13) |
| MCP 도구 호출 탈옥 탐지 | 가드레일 | Beta (2026-10-21) |
| 외부 가드레일 (External guardrail, 구 파트너 가드레일·외부 서비스 정책) | 가드레일 | Beta (2026-10-07) |
| 임베딩 입력 가드레일 | 가드레일 | Beta (2026-11-18) |
| 스트리밍 응답 평가 | 가드레일 | Beta (2026-11-18) |
| 카탈로그·스키마·메타스토어 범위 가드레일 (ABAC 정책) | 가드레일 | Beta (2026-12-04) |
| Insights | 모니터링 | Beta (2026-11-17) |
| 통합 트레이스에서 가드레일 결정 확인 | 모니터링 | Beta (2026-12-07) |
| 사용량 테이블의 신원·예산·트레이스·코딩 에이전트 모드 필드 | 모니터링 | Public Preview (2026-12-12) |
| 요청 단위 비용 추적 (`system.ai_gateway.cost`) | 모니터링 | Beta (2026-12-17) |
| 서비스 일시 중지·재개 (Suspend and resume) | 서비스 관리 | 표기 없음 (2026-12-18) |

## 접근 제어

Unity Catalog 권한이 "누가 서비스를 호출할 수 있는가"를 정하고, 서비스 정책이 "호출 내용을 어떻게 처리하는가"를 정합니다. 문서의 대상 자산은 다음과 같습니다.

| 대상 | 설명 |
|---|---|
| 모델 서비스 (Model services) | 커스텀 모델 서비스 생성 가능 |
| 모델 제공자 서비스 (Model provider services) | 외부 모델 제공자 연결 |
| MCP 서비스 | MCP 도구 서버 |
| 에이전트 서비스 | 서비스 정책 대상이 아님 (문서 명시) |

> **참고** 2026-12-18 릴리즈 노트에 따르면 MCP 서비스, 모델 서비스, 모델 제공자 서비스를 일시 중지(suspend)해 장애 대응 중 새 요청을 막고, 권한이나 구성을 바꾸지 않은 채 다시 재개(resume)할 수 있습니다. 메타스토어 관리자, 소유권, 또는 서비스의 `MANAGE`가 필요합니다.

## 트래픽 관리: 속도 제한 (Rate limits)

### 무엇을 제한하는가

| 서비스 종류 | 제한 단위 |
|---|---|
| 모델 서비스 | 분당 요청 수 (QPM) 과 분당 토큰 수 (TPM) |
| MCP 서비스 | QPM만. 토큰 기반 제한은 적용되지 않음 |

### 적용 범위

| 범위 | 의미 |
|---|---|
| Service | 서비스 전체 최대치. 사용자와 무관하게 모든 트래픽에 적용. 초과하면 모든 요청이 차단됨 |
| User (Default) | 모든 사용자에 대한 사용자별 기본 한도. 커스텀 한도가 있으면 그것이 우선 |
| Custom, individual | 특정 사용자 또는 서비스 프린시펄별 한도. 그룹 한도보다 우선 |
| Custom, user group | 그룹 구성원 전체가 공유하는 한도 |

### 설정 절차와 값의 한도

1. 모델 서비스 또는 MCP 서비스 구성을 엽니다.
2. **Rate limits** 를 선택합니다.
3. 서비스, 기본 사용자, 커스텀 사용자 또는 그룹 단위로 한도를 설정합니다.

이 서비스 한도는 모델의 Metrics 탭에 보이는 워크스페이스 수준 pay-per-token 할당량(quota)과 별개입니다.

문서는 REST API, Databricks SDK, CLI, Terraform으로도 설정할 수 있다고 설명하지만 코드 예제는 싣지 않았습니다. 이 장도 예제를 추정하지 않았습니다.

| 항목 | 값 (문서 원문) |
|---|---|
| 서비스당 한도 개수 | 최대 20개 |
| 서비스당 그룹 전용 한도 | 최대 5개 |
| 기본 설정 | 사용자 한도와 서비스 한도 모두 기본 설정 없음 |

### 우선순위와 초과 동작

- 요청 기반 한도와 토큰 기반 한도가 동시에 걸리면 더 엄격한 쪽이 적용됩니다.
- 사용자 전용 한도와 그룹 한도가 동시에 있으면 사용자 전용 한도가 적용됩니다.
- 여러 그룹에 속하고 그룹마다 한도가 다르면, 모든 그룹의 QPM 한도를 넘었을 때만(또는 모든 그룹의 TPM 한도를 넘었을 때만) 제한됩니다.
- 쿼리 권한이 있는 사용자에게만 한도가 적용됩니다.
- 초과하면 HTTP **429** 가 반환됩니다. 클라이언트는 지수 백오프로 재시도해야 합니다.
- 동시 요청은 미리 검사되지 않으므로 순간 폭주는 사용량 집계 전에 통과할 수 있습니다. 한도는 서비스 인스턴스마다 따로 적용되어, 특히 생성 직후에는 짧은 초과가 생길 수 있고 평균은 설정 한도로 수렴한다고 문서가 설명합니다.

> **주의** 한도는 "정확한 상한"이 아니라 평균 수렴 방식입니다. 비용이나 계약상 상한이 필요하면 예산 기능(Manage budgets, 문서 목차에 있음)과 사용량 대시보드를 함께 확인하십시오. 2026-11-01부터 예산에는 `ai_parse_document`, `ai_extract`, `ai_classify` 같은 작업별 AI Functions 지출도 포함됩니다. Spend Status API로 예산 대비 사용량을 조회할 수 있고, 지출 임계값 소진 시 웹훅을 호출하는 예산 알림은 Beta입니다. Unity Gateway 범위 예산(Genie 예산 포함)은 월별 사용자별 임계값에 더해 일별 사용자별 임계값도 지원하며, 기간마다 알림·웹훅·사용 차단 조치를 따로 설정할 수 있습니다. 일별 임계값은 00:00 UTC에 초기화됩니다.

## 사용량 추적 (Usage tracking)

Unity Gateway는 모델 서비스, 모델 제공자 서비스, MCP 서비스의 요청을 기록합니다. 기록 출처는 AI Functions, 코딩 에이전트, Databricks Apps, AI Playground 등입니다. 각 레코드는 요청자와 서비스 정보, 응답 상태, 토큰 사용량과 지연 시간, MCP 호출 메타데이터, 코딩 에이전트 세션 메타데이터를 담습니다.

### 시스템 테이블 `system.ai_gateway.usage`의 주요 컬럼

| 분류 | 컬럼 |
|---|---|
| 식별 | `account_id`, `workspace_id`, `request_id`, `invocation_id` |
| 서비스 | `service_type`, `service_id`, `service_name`, `endpoint_name`, `service_tags`, `endpoint_tags` |
| 요청자 | `requester`, `requester_type`, `auth_mode`, `ip_address`, `user_agent` |
| 시간 | `event_time`, `latency_ms`, `time_to_first_byte_ms` |
| 토큰 | `input_tokens`, `output_tokens`, `total_tokens`, `token_details` |
| 귀속 | `request_tags`, `invocation_metadata`, `session_metadata` |
| 결과 | `status_code`, `routing_information`, `mcp_metadata` |

2026-12-12 릴리즈 노트(Public Preview)에 따르면 테이블에 요청 신원(`run_by`, `run_as`), 예산 결정, 트레이스·스팬 ID, MCP 서비스 정책 결과, 코딩 에이전트 상호작용 모드와 기본 모델이 추가되었습니다.

테이블 이름과 컬럼은 위 표 기준입니다. 조회 쿼리 예제는 문서에 없으므로 이 장에서 쓰지 않았습니다. 집계는 `system.ai_gateway.usage`의 컬럼으로 직접 작성하십시오.

> **참고** `session_metadata`의 `coding_agent`, `agent_version`, `surface`는 클라이언트가 요청 헤더로 보고하는 값이며, Unity Gateway는 이 값을 검증하지 않습니다. `coding_agent`는 `Databricks-Custom-Coding-Agent` 요청 헤더에 값이 있으면 그 값을 쓰고, 없으면 User-Agent 헤더에서 추론합니다.

### 값과 주기

| 항목 | 내용 (문서 원문) |
|---|---|
| `service_type` | `MODEL_SERVICE`, `MCP_SERVICE`, `MODEL_PROVIDER_SERVICE` |
| `auth_mode` | `PAT` 또는 `OAUTH` |
| `invocation_metadata.source` | `AI_PLAYGROUND`, `EXTERNAL_CLIENT`, `AI_QUERY`, `DATABRICKS_APPS`, `GUARDRAIL`, `MANAGED_AGENT`, `ROUTER`, `WEB_SEARCH`, `SAFEGUARD_CLASSIFIER` |
| `invocation_metadata.service_tier` | 모델 제공자가 응답에 보고한 서비스 티어(예: `default`, `priority`) |
| AI Functions | 2026-12-15 릴리즈 노트부터 `system.ai_gateway.usage`가 AI Functions 사용량(실행한 사람, 요청 지연 시간, 실패)을 기록. `ai_parse_document`는 성공·실패 페이지 수도 기록 |
| 반영 시간 | 거의 실시간(near real time). 보통 요청 후 몇 분 이내(이전에는 1시간 이내). 새 워크스페이스는 더 걸릴 수 있다 |
| 대시보드 갱신 | 예약 갱신은 6시간마다 |
| 토큰 미추적 | 스트리밍이 아니고 임베딩도 아닌 응답이 1 MiB를 넘으면 토큰을 추적하지 않음 |
| 보존 기간 | 문서에 명시 없음 |

### 권한과 대시보드 설정

- 기본적으로 시스템 테이블의 모든 행은 **계정 관리자** 가 조회할 수 있습니다. 계정 관리자이면서 메타스토어 관리자인 사용자가 다른 사용자에게 접근 권한을 줄 수 있습니다. 시스템 테이블 권한을 부여해 다른 사용자에게 열 수 있습니다.
- 모든 계정 사용자는 시스템 뷰(system view) `system.ai_gateway_by_principal.usage`를 조회할 수 있으며, 이 뷰는 본인에게 권한이 있는 행만 돌려줍니다. 그룹을 통해 가진 권한도 포함됩니다. 시스템 뷰를 조회하려면 Databricks Runtime 19 이상을 씁니다.
- 대시보드는 계정 관리자가 **Govern > Create Usage Dashboard** 에서 만듭니다. 범위는 계정 또는 워크스페이스를 고르고, 데이터 권한을 설정하고, 자동 업데이트와 예약 갱신을 켤 수 있습니다.
- 대시보드 조회 주체에도 기반 시스템 테이블 접근 권한이 있어야 합니다.

> **참고** Unity Gateway Insights(Beta)는 사람들이 에이전트를 어떻게 쓰는지, 토큰이 어디서 낭비되는지 보여 주는 보고서를 만듭니다. Genie Code가 통합 트레이스 테이블(unified trace table)의 세션 샘플로 각 보고서를 작성합니다.

> **참고** 사용량 추적은 과금되는 Unity Gateway 기능입니다. 단가는 Unity Gateway 가격 페이지에서 확인하십시오. 이 장은 단가를 쓰지 않았습니다.

> **참고** 요청 단위 비용 추적(Beta)은 `system.ai_gateway.cost`로 Unity Gateway를 거친 요청별 지출을 분석합니다. Databricks 호스팅 모델 요금과 외부 모델의 추정 지출을 포함하며, 사용량 레코드·트레이스와 조인해 모델·사용자·코딩 에이전트 세션별 지출을 볼 수 있습니다.

> **주의** What's coming 공지에 따르면 2027-01-05 이후 Unity Gateway 트레이스 쓰기(trace writes)가 과금됩니다. 기능 유형 `UNIFIED_TRACING`의 Unity Gateway 사용량으로, 추론 테이블과 같은 SKU로 청구됩니다. 모델 서비스 호출, MCP 호출, OTLP로 수집한 스팬, 피드백 트레이스가 대상이며, 그 이전의 쓰기는 소급 과금되지 않습니다.

> **참고** 통합 트레이스(unified traces)는 가드레일 평가와 평가기 호출을 보여 줍니다(Beta). 어느 가드레일이 요청을 차단하거나 바꿨는지 찾고, 평가기 지연 시간을 재고, Log 모드 판정과 실제 집행 결과를 비교할 수 있습니다.

## 가드레일과 서비스 정책 (Service policies, Beta)

> **참고** 공식 문서는 이 영역을 **Guardrails for AI services** (구 Service policies for AI securables)로 개편했습니다. 가드레일은 Unity Gateway에서 AI 서비스로 가는 각 요청과 그 응답의 내용을 검사합니다. 가드레일 유형은 **내장 가드레일(Built-in guardrails)**, **커스텀 가드레일(Custom guardrails)**, **외부 가드레일(External guardrails)** 세 가지입니다. 문서는 내장 가드레일이 위험을 다루면 그것부터 쓰고, 내장 가드레일이 다루지 않는 규칙은 커스텀 가드레일로, 벤더의 판단을 따르려면 외부 가드레일을 쓰라고 안내합니다.

서비스 정책은 등록된 AI 서비스와의 상호작용 **내용** 을 제어합니다. 요청 또는 응답 내용과 호출자를 기준으로 각 상호작용의 처리 방식을 **ALLOW, DENY, ASK** 중 하나로 결정합니다. ASK는 MCP 서비스에만 적용됩니다. 커스텀 정책 함수가 모델 서비스나 모델 제공자 서비스에서 ASK를 반환하면 요청 또는 응답이 차단됩니다. 채팅형 API에서 DENY는 오류 상태 대신 **HTTP 200** 응답으로 돌아오며, 차단한 정책 이름과 차단 사유가 함께 담깁니다. 전체 대화 이력을 다시 보내는 코딩 에이전트가 이후 턴마다 같은 차단을 다시 일으키지 않도록 하기 위해서입니다. 임베딩 입력이 거부되면 HTTP 400이 반환되고, 모델이 실행되기 전에 요청 전체가 차단됩니다.

### 정책 종류

| 종류 | 이름 또는 형태 | 역할 (문서 원문) |
|---|---|---|
| 내장 정책 | `system.ai.block_unsafe_content` | 안전하지 않거나 유해한 내용을 거부 |
| 내장 정책 | `system.ai.block_jailbreak` | 탈옥과 프롬프트 인젝션 탐지 |
| 내장 정책 | `system.ai.block_hallucination` | 환각(hallucination) 응답을 거부 |
| 내장 정책 | `system.ai.detect_sensitive_data` | 신용카드, 주민번호 같은 구조화된 민감 정보를 탐지하고 차단 또는 마스킹. 평가 모델 없이 정규식·체크섬·문맥 키워드로 결정적으로 탐지하므로 지연이 50 ms 미만이고 결과가 매번 같음 |
| 내장 정책 | `system.ai.github_policy` | Unity Catalog 권한과 함께 코딩 에이전트의 GitHub MCP 도구 접근을 제한 |
| 커스텀 정책 | SQL 사용자 정의 함수 | 직접 정한 규칙으로 판단 |
| 커스텀 정책 | Python 함수 (Beta) | 정규식, Python 패키지, 서비스 자격 증명을 통한 외부 가드레일 호출처럼 SQL로 표현하기 어려운 규칙. 일부 리전에서만 제공 |
| 커스텀 정책 | LLM-as-a-judge | 자연어 기준으로 내용을 분류 |
| 외부 가드레일 (외부 서비스 정책) | 제3자 가드레일 벤더 | 벤더의 판단을 따름. ALLOW 또는 DENY를 반환하며, MCP 도구 호출에서는 사용자 승인을 기다리는 ASK도 반환 가능. 내용 가림(redact)은 불가 |

### 적용 대상과 활성화

- 적용 대상은 MCP 서비스, 모델 서비스, 모델 제공자 서비스입니다.
- 단건 또는 배치 임베딩 입력에도 서비스 정책을 적용해 민감 데이터를 마스킹하거나 해당 요청을 거부하고, 모델 실행 전에 안전하지 않은 내용을 거부할 수 있습니다(Beta). 임베딩 요청은 입력 단계만 지원하며, 결과 벡터는 어떤 정책도 평가하지 않습니다.
- 내장 정책은 Unity Gateway UI에서 이름으로 붙입니다.
- 2026년 12월 릴리즈 노트(2026-12-04)에 따르면 가드레일은 Unity Catalog ABAC 정책(`POLICY_TYPE_SERVICE`)이며, 서비스 하나뿐 아니라 카탈로그·스키마·메타스토어(Beta)에도 붙일 수 있습니다. 카탈로그나 스키마에 붙인 가드레일은 나중에 만든 하위 서비스에도 적용되고 **Inherited** 태그로 보입니다. 범위마다 최대 16개, 메타스토어당 최대 10,000개입니다. 붙이는 권한은 범위별로 다릅니다(메타스토어: 메타스토어 관리자, 카탈로그: 소유자 또는 `MANAGE`, 스키마: 스키마 `MANAGE`와 `USE CATALOG`, 서비스: 서비스 `MANAGE`와 상위 `USE CATALOG`·`USE SCHEMA`). `CREATE POLICY` SQL로는 만들 수 없고 UI, REST API, CLI, SDK, Terraform을 씁니다.
- 예전에 서비스 하나에 붙인 가드레일은 **Legacy** 로 표시되며 읽기 전용입니다. 계속 집행되지만 새로 만들거나 고칠 수 없고 자동 변환되지 않으므로 이전 가이드에 따라 직접(또는 Genie Code로) 옮깁니다.
- 내장 정책의 평가 모델은 모델 서비스에 `EXECUTE`가 있어야 하며, 카탈로그와 스키마의 `USE CATALOG`, `USE SCHEMA`도 필요합니다. 붙일 때 검사합니다.
- 관리자는 **Previews** 페이지에서 **Unity Gateway Service Policies** 프리뷰를 켜야 합니다. 정책은 Beta입니다. 규정 준수 보안 프로필(compliance security profile)을 쓰지 않는 워크스페이스에서는 Enhanced Unity Gateway에 등록된 계정이면 이 프리뷰가 기본으로 켜져 있고, 워크스페이스 관리자가 끌 수 있습니다.

### 평가 순서와 실패 동작

| 항목 | 내용 (문서 원문) |
|---|---|
| 순서 | 각 연결에 **rank** 가 있으며, 입력은 오름차순, 출력은 내림차순으로 평가. 한 rank에서 DENY가 나오면 이후 rank는 평가하지 않음 |
| 같은 rank | 같은 rank의 가드레일은 사용자가 정할 수 없는 고정 순서로 하나씩 실행됨. 채팅형 모델 API와 MCP 도구 호출에서는 레거시 가드레일을 두 단계로 평가: 차단형 LLM-as-a-judge 레거시 가드레일이 먼저 병렬로 실행되고, 여기서 DENY가 없을 때만 커스텀 정책 함수, 외부 가드레일, `system.ai.detect_sensitive_data`, ASK 정책이 순차 단계에서 실행됨. 순차 단계는 DENY가 나와도 멈추지 않고 모두 실행됨 |
| 같은 rank (임베딩) | judge를 레거시 judge까지 포함해 한 번에 하나씩 실행하며, 입력 항목은 최대 4개까지 동시에 검사. judge가 DENY하면 그 rank의 나머지 가드레일은 건너뜀 |
| 로그 모드 | 정책을 Log 모드로 두면 차단하지 않고 결정만 기록 |
| 평가 실패 | "평가 중 발생한 오류는 DENY"로 처리 (fail closed). 타임아웃도 오류에 포함 |
| 외부 정책 | Enforce 모드에서 벤더 엔드포인트에 닿지 않거나 쓸 수 없는 응답이 와도 DENY. 벤더 장애 시 통과시키도록 설정할 수 없음. 호출자의 인증된 신원은 보내지 않지만, 호출자가 붙인 요청 태그(request tags)는 Log 모드에서도 보냄. 스트리밍 평가에서는 출력 단계가 응답 하나당 벤더를 여러 번 호출할 수 있음. 벤더 대기 시간(Timeout in seconds)은 0.001~10초, 기본 5초이며 시간 안에 답이 없으면 평가가 실패해 Enforce 모드 정책은 호출을 거부. Provider configuration JSON은 정책 평가 시 요청의 `config` 필드로 벤더에 전달됨 |

> **주의** fail closed는 보안에는 안전하지만, 정책 평가 모델이 장애 나면 정상 요청도 모두 차단됩니다. 운영 전에 타임아웃과 장애 시 동작을 테스트하고, 로그 모드로 먼저 관찰하십시오.

### 스트리밍 응답 평가 (Beta)

지원되는 채팅형 모델 API로 가는 스트리밍 요청에서는 각 정책의 **Response evaluation** 설정이 출력 정책의 처리 방식을 정합니다. 이 기능은 **Unity Gateway Service Policies** 프리뷰에 포함되며 별도 토글이 없습니다.

| 설정 | 동작 (문서 원문) |
|---|---|
| Full response evaluation | 출력 정책이 전체 응답을 평가한 뒤에야 응답을 내보냄. 현재 문서는 가드레일의 기본값으로 표기 |
| Streaming evaluation | 모델이 생성하는 동안 출력 정책이 응답을 검사하고, 승인된 텍스트를 모델이 끝나기 전에 내보냄. 보통 짧은 꼬리(tail)를 다음 검사나 스트림 종료까지 보류 |

- Response evaluation 설정이 없는 레거시 가드레일은 스트리밍 평가를 씁니다. 2026-11-18 릴리즈 노트는 기존 정책을 포함해 출력 정책의 기본값이 스트리밍 평가라고 안내했으므로, 기존 정책의 설정 값을 직접 확인하십시오.
- 전체 응답이 통과하기 전에는 어떤 텍스트도 클라이언트에 도달하면 안 되거나, 커스텀 정책이 완성된 답이나 토큰 사용량 같은 최종 필드를 필요로 하면 Full response evaluation을 선택합니다.
- 요청에 적용되는 출력 정책 중 하나라도 전체 응답 평가를 쓰면 모든 출력 정책이 전체 응답을 평가합니다. 모든 출력 정책이 스트리밍 평가일 때만 응답이 스트리밍됩니다.
- 비스트리밍 채팅형 요청과 MCP 도구 결과에는 출력 정책이 전체 응답 평가를 씁니다.
- 정책이 스트리밍 응답을 거부하면 아직 내보내지 않은 텍스트를 보류하고, 서비스 정책이 응답을 차단했다는 메시지를 덧붙인 뒤 스트림을 끝냅니다. 이미 내보낸 텍스트는 클라이언트에 남습니다.

> **주의** 스트리밍 평가에서 이미 내보낸 텍스트는 거부나 평가 오류가 나도 회수할 수 없습니다. 문서는 보류하는 짧은 꼬리(held tail)가 경계 위험을 줄이지만 민감한 내용이 클라이언트에 도달하지 않는다고 보장하지는 않는다고 설명합니다.

> **참고** 세부 생성 절차는 문서의 "Create and attach a service policy" 페이지에 있으며, 이 페이지는 UI 단계와 SQL·API 예제를 싣지 않았습니다. 확인하지 못한 설정은 이 장에서 쓰지 않았습니다.

## 레거시 AI Gateway (서빙 엔드포인트 설정)

Model Serving 엔드포인트 생성 화면의 **AI Gateway** 섹션은 문서에서 **legacy** 입니다. 문서는 새 Unity Gateway 경험이 일반 공개되었다고 안내합니다. 기존 엔드포인트에서 쓰는 기능은 아래와 같습니다.

| 기능 | 설정 방법 (문서) | 조건·제약 |
|---|---|---|
| 사용량 추적 | "Enable usage tracking" 선택 | Unity Catalog 필요. `system.serving.endpoint_usage`, `system.serving.served_entities` 공유. 기본적으로 계정 관리자만 조회. 토큰 수가 없으면 (`text_length`+1)/4로 추정 |
| 페이로드 로깅 | "Enable inference tables" 선택 | Unity Catalog와 `CREATE TABLE` 권한 필요. 1 MiB 초과 페이로드는 기록 안 됨. 스트리밍 지원 |
| 속도 제한 | "Rate limits" 선택 | QPM 또는 TPM. 엔드포인트, 기본 사용자, 개별 사용자·서비스 프린시펄·그룹 단위. 합계 20개, 그룹 5개 |
| 트래픽 분할 | Served entities 섹션에서 모델별 비율 설정 | 0%인 모델은 폴백 전용 |
| 폴백 | "Enable fallbacks" 선택 | 429 또는 5XX에서 발동. 트래픽 비율이 아니라 나열 순서대로 시도. 최대 2개. 외부 모델에서만 지원 |
| 안전 필터 (Public Preview) | "Safety" 선택 | 안전하지 않은 내용 필터링 |
| PII 탐지 (Public Preview) | Block, Mask, None 중 선택 | 이름, 주소, 카드번호 등 |

> **주의** 내장 안전·PII 가드레일은 OpenAI 호환 Chat Completions·Completions 요청과 비스트리밍 응답을 지원하고, 임베딩 요청은 입력 가드레일만 지원합니다. 내장·커스텀 가드레일은 네이티브 Anthropic Messages, Gemini `generateContent`·`streamGenerateContent`, TypeSafe System One API 형식 요청을 지원하지 않으며, 가드레일이 켜져 있으면 이 형식의 요청은 HTTP 400 오류를 반환합니다. 내장 입력 안전·PII 가드레일을 켰다면 Chat Completions 요청에 지원되는 대화 이력(chat history)을 보내야 합니다. 지원되지 않는 이력은 입력 검사를 완전히 거치지 않고 모델에 닿을 수 있고, 게이트웨이가 요청을 모델에 보내기 전에 HTTP 400을 반환할 수도 있습니다.

- 엔드포인트 관리 작업에는 `CAN MANAGE`가 필요합니다. 생성자에게 자동 부여됩니다.
- 가드레일과 한도를 우회하지 못하도록 엔드포인트 생성과 `CAN MANAGE`는 관리자에게만 주고, 나머지는 쿼리 권한만 주라고 문서가 권장합니다.
- 설정 반영은 약 20~40초, 한도 변경은 최대 60초 걸립니다.
- 제약: TPM 한도는 커스텀 모델과 에이전트 엔드포인트에 적용할 수 없습니다. 폴백은 외부 모델만 지원합니다. 가드레일의 출력 검사는 임베딩 모델과 스트리밍에서 지원되지 않습니다.
- REST 세부는 `PUT /api/2.0/serving-endpoints/{name}/ai-gateway`를 보라고 문서가 안내합니다.

## 트레이드오프

| 선택지 | 장점 | 단점 |
|---|---|---|
| Unity Gateway로 중앙 통제 | 한도, 사용량, 정책이 한 체계에 있다 | 서비스 정책은 Beta이고 프리뷰 활성화가 필요하다 |
| 레거시 AI Gateway (엔드포인트 단위) | 엔드포인트 설정 화면에서 바로 켠다 | 문서가 legacy로 표기한다. 에이전트 엔드포인트는 한도 등 일부 기능이 제한된다 |
| 애플리케이션 코드에서 자체 한도 | 로직을 자유롭게 만든다 | 여러 앱과 모델에 같은 정책을 맞추기 어렵다 |

## 주의사항

- **두 체계를 혼동하지 마십시오.** 엔드포인트 화면의 AI Gateway(legacy)와 Unity Gateway 설정은 별개입니다. 새 정책은 Unity Gateway 쪽에서 설계하는 것이 문서 방향과 맞습니다.
- **로그 모드로 먼저 관찰하십시오.** 서비스 정책은 fail closed이므로, 바로 DENY로 붙이면 장애가 곧 차단으로 이어집니다.
- **429를 재시도 로직에 넣으십시오.** 지수 백오프가 문서 권장입니다.
- **사용량 테이블 권한을 설계하십시오.** 기본은 두 관리자 역할이 필요합니다.
- **내장 정책 평가 모델 권한을 확인하십시오.** `EXECUTE`가 없으면 붙이기 자체가 실패합니다.

## 참고 문서

- [Manage guardrails](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/manage-guardrails)
- [Migrate legacy guardrails](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/migrate-legacy-guardrails)
- [AI governance with Unity Gateway (개요)](https://docs.databricks.com/aws/en/ai-gateway/)
- [Apply rate limits](https://docs.databricks.com/aws/en/ai-gateway/rate-limits)
- [Monitor usage](https://docs.databricks.com/aws/en/ai-gateway/usage-tracking)
- [Guardrails for AI services (구 Service policies for AI securables)](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/)
- [Enforce an external guardrail](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/external-policies)
- [Configure governance on model serving endpoints (legacy)](https://docs.databricks.com/aws/en/ai-gateway/configure-ai-gateway-endpoints)
- [Unity Gateway 릴리즈 노트](https://docs.databricks.com/aws/en/release-notes/unity-gateway)
- [Write custom service policies in Python (릴리즈 노트, 2026년 11월)](https://docs.databricks.com/aws/en/release-notes/product/2026/november#write-custom-service-policies-in-python-beta)
- [AI Functions usage is now included in Unity Gateway budgets](https://docs.databricks.com/aws/en/release-notes/product/2026/november#ai-functions-usage-is-now-included-in-unity-gateway-budgets)
- [Check budget usage with the Spend Status API](https://docs.databricks.com/aws/en/release-notes/product/2026/october#check-budget-usage-with-the-spend-status-api)
- [Budget alerts can now trigger webhooks (Beta)](https://docs.databricks.com/aws/en/release-notes/unity-gateway#budget-alerts-can-now-trigger-webhooks-beta)
- [Evaluate streaming responses incrementally with service policies (Beta)](https://docs.databricks.com/aws/en/release-notes/product/2026/november#evaluate-streaming-responses-incrementally-with-service-policies-beta)
- [Service policies protect embedding inputs (Beta)](https://docs.databricks.com/aws/en/release-notes/product/2026/november#service-policies-protect-embedding-inputs-beta)
- [Budgets now support daily thresholds in addition to monthly thresholds](https://docs.databricks.com/aws/en/release-notes/product/2026/november#budgets-now-support-daily-thresholds-in-addition-to-monthly-thresholds)
- [Analyze agent usage and find wasted tokens with Unity Gateway Insights (Beta)](https://docs.databricks.com/aws/en/release-notes/product/2026/november#analyze-agent-usage-and-find-wasted-tokens-with-unity-gateway-insights-beta)
- [Usage tracking adds identity, budget, trace, and session fields (Public Preview)](https://docs.databricks.com/aws/en/release-notes/product/2026/december#usage-tracking-adds-identity-budget-trace-and-session-fields-public-preview)
- [Near real-time Unity Gateway usage tracking](https://docs.databricks.com/aws/en/release-notes/product/2026/december#near-real-time-unity-gateway-usage-tracking)
- [AI Functions usage tracking](https://docs.databricks.com/aws/en/release-notes/unity-gateway#ai-functions-usage-tracking)
- [Request-level cost tracking (Beta)](https://docs.databricks.com/aws/en/release-notes/product/2026/december#request-level-cost-tracking-beta)
- [Suspend and resume Unity Gateway services](https://docs.databricks.com/aws/en/release-notes/product/2026/december#suspend-and-resume-unity-gateway-services)
- [Inspect service policy decisions in unified traces (Beta)](https://docs.databricks.com/aws/en/release-notes/unity-gateway#inspect-service-policy-decisions-in-unified-traces-beta)
- [Upcoming charges for Unity Gateway trace writes (What's coming)](https://docs.databricks.com/aws/en/release-notes/whats-coming#upcoming-charges-for-unity-gateway-trace-writes)
