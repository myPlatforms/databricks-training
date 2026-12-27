# Model Serving 커스텀 모델

> 기준일: 2026-12-28 · 근거: 공식 문서 · 수준: 200

Model Serving은 등록된 모델을 REST 엔드포인트로 노출하는 관리형 서빙 기능입니다. 이 페이지는 **커스텀 모델**(MLflow 형식의 Python 모델)의 엔드포인트를 다룹니다. Foundation Model APIs와 외부 모델은 [Foundation Model APIs](foundation-model-apis.md)에서, 게이트웨이 거버넌스는 [Unity Gateway](unity-gateway.md)에서 다룹니다.

## 왜 필요한가

| 이전 방식의 한계 | Model Serving이 해결하는 것 |
|---|---|
| 모델을 웹 서버에 직접 올려 운영한다 | 등록된 모델 버전을 선택해 관리형 엔드포인트로 배포한다 |
| 트래픽 증가에 맞춰 서버를 수동으로 늘린다 | 워크로드 크기와 동시성 설정에 따라 스케일링한다 |
| 모델 교체마다 클라이언트 코드를 바꾼다 | 엔드포인트 이름은 그대로 두고 서빙 구성(served entity)을 바꾼다 |

## 핵심 개념

| 용어 | 의미 |
|---|---|
| 서빙 엔드포인트(Serving endpoint) | 클라이언트가 호출하는 REST 주소. 이름으로 식별한다 |
| 서빙 엔티티(Served entity) | 엔드포인트가 실제로 서빙하는 모델 버전. `served_entities` 설정 항목이다 |
| 트래픽 설정(traffic config) | 여러 서빙 엔티티에 트래픽 비율을 나누는 설정 |
| 워크로드 크기(workload size) | 컴퓨트 규모. UI에서는 Small, Medium, Large 등 scale-out 단위로 고른다 |
| 스케일 투 제로(Scale to zero) | 요청이 없을 때 리소스를 0으로 줄이는 설정 |

> **참고** 문서는 엔드포인트 이름에 `databricks-` 접두사를 쓸 수 없다고 명시합니다. 예약 이유는 문서에 설명되어 있지 않습니다.

## 어떻게 동작하는가

### 생성 흐름

1. **Serving** 을 열고 **Create serving endpoint** 를 클릭합니다.
2. 엔드포인트 이름을 입력합니다.
3. 서빙 엔티티에서 **My models - Unity Catalog**(권장) 또는 **My models - Model Registry** 를 고르고, 모델과 버전을 지정합니다.
4. 트래픽 비율, 컴퓨트 유형과 크기, scale-out, 스케일 투 제로 여부를 설정합니다.
5. 필요하면 고급 구성에서 서빙 엔티티를 더 추가합니다.
6. **Create** 를 클릭합니다. 생성 직후 상태는 **Not ready** 입니다.

### 상태 값

문서가 정의한 상태 값은 다음과 같습니다.

| 대상 | 필드·표시 | 의미 (문서 설명) |
|---|---|---|
| 엔드포인트 | UI "Not ready" | 배포가 아직 끝나지 않은 상태 |
| 엔드포인트 | `state.ready` = `READY` | 엔드포인트 배포가 끝난 상태. `READY`여도 잠시 동안 쿼리에 404(`The given endpoint is not ready to serve traffic yet, please retry later.`)를 돌려줄 수 있습니다 |
| 엔드포인트 | `state.config_update` = `NOT_UPDATING` | 진행 중인 업데이트가 없는 상태. 다른 값은 `IN_PROGRESS`, `UPDATE_FAILED`, `UPDATE_CANCELED` |
| 서빙 엔티티 | `state.deployment` = `DEPLOYMENT_READY` | 엔티티 배포가 준비된 상태 |

UI에 표시되는 엔드포인트 상태는 Ready, Ready (Updating), Ready (Update failed), Ready (Update canceled), Not ready, Not ready (Updating), Not ready (Update failed), Not ready (Update canceled), Not ready (Stopped) 중 하나입니다. Updating은 구성 업데이트가 진행 중, Update failed는 마지막 변경 실패, Update canceled는 마지막 변경 취소, Stopped는 중지되어 시작 전까지 쿼리가 실패하는 상태입니다.

> **참고** Serving UI에서 커스텀 모델 엔드포인트의 상세 페이지는 열려 있는 동안 상태를 갱신하지만, 엔드포인트 목록은 갱신되지 않으므로 다시 불러와야 변경이 보입니다.

> **주의** 배포 실패 문서는 업데이트 중 빌드나 모델 로드가 실패하면 "the endpoint keeps serving its previous configuration"이라고 설명합니다. 실패 원인은 **Overview** 탭의 "Endpoint update failed" 알림(`Failed to deploy <names>: <message>` 형식), State 열의 서빙 엔터티 상태에 마우스를 올렸을 때 나오는 메시지, **Logs** 탭의 빌드·서비스 로그, **Deployments** 탭의 컨테이너 빌드 진행에서 확인합니다. API 응답의 서빙 엔터티 상태에도 `deployment_state_message` 필드가 있지만, 엔드포인트 관리 문서는 이 필드의 내용을 설명하지 않습니다.

## 어떻게 쓰는가

### REST API로 생성

엔드포인트 생성 호출의 형태는 다음과 같습니다. `name`과 `config.served_entities`가 필수 구성입니다.

```bash
databricks api post /api/2.0/serving-endpoints --json '{
  "name": "churn-endpoint",
  "config": {
    "served_entities": [
      {
        "name": "churn-v2",
        "entity_name": "prod.ml_team.churn_model",
        "entity_version": "2",
        "workload_size": "Small",
        "scale_to_zero_enabled": false
      }
    ],
    "traffic_config": {
      "routes": [
        { "served_model_name": "churn-v2", "traffic_percentage": 100 }
      ]
    }
  }
}'
```

`entity_name`은 Unity Catalog의 `catalog.schema.model` 형식이고, `entity_version`은 등록된 버전 번호입니다.

### 구성 업데이트

업데이트는 `PUT /api/2.0/serving-endpoints/{name}/config`로 보냅니다. 서빙 엔티티와 트래픽 설정을 함께 넘깁니다.

```bash
databricks api put /api/2.0/serving-endpoints/churn-endpoint/config --json '{
  "served_entities": [
    {
      "name": "churn-v3",
      "entity_name": "prod.ml_team.churn_model",
      "entity_version": "3",
      "workload_size": "Small",
      "scale_to_zero_enabled": false
    }
  ],
  "traffic_config": {
    "routes": [
      { "served_model_name": "churn-v3", "traffic_percentage": 100 }
    ]
  }
}'
```

> **참고** 업데이트는 10~25분이 걸릴 수 있다고 문서가 설명합니다. 업데이트 중에는 상태가 "Not ready (Updating)"로 보입니다.

### 상태 조회, 중지, 시작, 삭제

| 작업 | REST 호출 (문서 명시) | 비고 |
|---|---|---|
| 상태 조회 | `GET /api/2.0/serving-endpoints/{name}` | `state` 필드 확인 |
| 중지 | `POST /api/2.0/serving-endpoints/{name}/config:stop` | 커스텀 모델 엔드포인트에서만, 진행 중 업데이트가 없을 때 가능 |
| 시작 | `POST /api/2.0/serving-endpoints/{name}/config:start` | 중지 전과 같은 속성의 새 구성 버전이 생성된다. 중지되어 있고 이미 시작 중이 아닌 엔드포인트만 시작할 수 있다 |
| 삭제 | `DELETE /api/2.0/serving-endpoints/{name}` | 되돌릴 수 없다 |

중지된 엔드포인트에 요청을 보내면 400 오류(`The given endpoint is stopped, please retry after starting the endpoint.`)가 반환됩니다. 중지된 엔드포인트의 provisioned concurrency는 워크스페이스 할당량에 포함되지 않습니다.

### 권한

엔드포인트 권한은 `CAN MANAGE` 권한이 있어야 바꿀 수 있습니다. CLI에서는 다음 형태를 씁니다.

```bash
databricks permissions get serving-endpoints <endpoint-id>
```

`permissions update`는 `access_control_list`에 `user_name`과 `permission_level`을 넣어 호출합니다. 사용자 이메일은 `user@example.com` 같은 자리 표시자로 바꿔 쓰십시오.

## 스케일링

| 설정 | 문서 원문의 설명 |
|---|---|
| `workload_size` | 워크로드 크기. 엔드포인트가 오토스케일하는 범위를 정한다. UI에서는 Small, Medium, Large로 고른다 |
| 동시성 | 최소·최대 provisioned concurrency가 있으며 값은 4의 배수여야 한다. 사용자 지정 범위는 CPU에서 `min_provisioned_concurrency`·`max_provisioned_concurrency`, GPU에서 `min_replicas`·`max_replicas`로 설정한다. 리소스 한도 문서 기준 provisioned concurrency는 엔드포인트·모델당 1024, 워크스페이스당 4096 |
| GPU 워크로드 유형 | `GPU_SMALL`, `GPU_MEDIUM`, `MULTIGPU_MEDIUM`, `GPU_MEDIUM_8`, `GPU_LARGE`(1xL40S), `GPU_XLARGE`(1xH100), `GPU_LARGE_RTX`(1xRTX PRO 6000). 일부 유형은 특정 리전에서만 제공된다 |
| CPU 워크로드 유형 | `CPU_MEDIUM`, `CPU_LARGE`(둘 다 Beta). 표준 `CPU` 유형보다 메모리가 더 필요한 모델용 |
| 스케일 투 제로 | `scale_to_zero_enabled`로 켠다. 문서는 운영 엔드포인트에 권장하지 않는다고 설명 |

> **주의** 스케일 투 제로를 켜면 요청이 다시 들어올 때 콜드 스타트(cold start) 지연이 생깁니다. 지연에 민감한 운영 엔드포인트에서는 끄는 것이 문서 권장입니다.

워크로드 크기별 범위는 CPU에서는 provisioned concurrency(동시에 처리하는 요청 수, 대략 QPS × 모델 실행 시간), GPU에서는 replica(모델을 서빙하는 GPU 인스턴스 수)로 정해집니다.

| 워크로드 크기 | CPU (provisioned concurrency) | GPU (replicas) |
|---|---|---|
| Small | 4 | 1 |
| Medium | 8-16 | 1-4 |
| Large | 16-64 | 4-8 |

스케일 투 제로를 켜면 모든 크기가 0까지 줄어듭니다. 일부 GPU 워크로드 유형은 다른 크기를 제공하며, Serving UI가 유형별로 쓸 수 있는 크기를 보여 줍니다. GPU에서 provisioned concurrency를 설정한 기존 구성은 계속 동작합니다.

> **주의** `GPU_XLARGE`는 오토스케일링과 스케일 투 제로를 지원하지 않습니다.

> **참고** 커스텀 모델 서빙 엔드포인트에 보내는 protobuf 요청은 `raw_input_contents` 대신 `fp32_contents` 같은 KServe v2 typed list로 텐서를 담을 수 있고, 모델은 텍스트·숫자 열을 가진 pandas DataFrame을 반환할 수 있습니다(열마다 출력 텐서 하나). 이 기능은 Public Preview이며 2026년 11월 23일 이후 배포한 엔드포인트에서만 쓸 수 있습니다.

## 트레이드오프

| 선택지 | 장점 | 단점 |
|---|---|---|
| 커스텀 모델 엔드포인트 | 직접 학습한 모델을 그대로 서빙한다 | 컴퓨트 크기와 동시성을 직접 맞춰야 한다 |
| Foundation Model APIs | 모델 호스팅을 Databricks가 맡는다 | 제공되는 모델 목록 안에서만 쓴다 |
| 외부 모델 | 외부 제공자의 모델을 같은 엔드포인트 형태로 쓴다 | 외부 제공자의 가용성과 정책에 의존한다 |

## 주의사항

- **엔드포인트 이름과 모델 버전을 분리하십시오.** 클라이언트는 엔드포인트 이름만 알고, 교체는 서빙 엔티티 업데이트로 하는 구성이 유지보수에 좋습니다.
- **Unity Catalog 모델을 우선 쓰십시오.** 문서가 "My models - Unity Catalog"를 권장합니다.
- **생성자 계정 상태를 확인하십시오.** 문서는 엔드포인트를 만든 사람이 워크스페이스 멤버에서 빠지면 업데이트가 `PERMISSION_DENIED`로 실패한다고 설명합니다. 또한 엔드포인트는 만든 신원(identity)으로 Unity Catalog 리소스에 접근하며 이 설정은 생성 후 바꿀 수 없으므로, 문서는 오래 쓸 엔드포인트를 서비스 프린시펄로 만들라고 권장합니다.
- **경로 최적화(Route optimization)는 생성 시점에 정하십시오.** 문서는 경로 최적화를 엔드포인트를 만들 때만 켤 수 있다고 설명합니다. 생성 요청에서 `name` 옆에 `"route_optimized": true`를 추가합니다.
- **생성 전에 Unity Catalog 권한을 확인하십시오.** 문서는 모델의 카탈로그에 `USE CATALOG`, 스키마에 `USE SCHEMA`, 모델에 `EXECUTE`가 필요하다고 적습니다.
- **운영 엔드포인트는 스케일 투 제로를 끄십시오.**
- **삭제 전에 호출하는 클라이언트를 확인하십시오.** 삭제는 되돌릴 수 없습니다.

## 참고 문서

- [Deployment failures in Model Serving](https://docs.databricks.com/aws/en/machine-learning/model-serving/model-serving-deployment-failures)
- [Deploy models using Model Serving](https://docs.databricks.com/aws/en/machine-learning/model-serving/)
- [Create and manage serving endpoints](https://docs.databricks.com/aws/en/machine-learning/model-serving/create-manage-serving-endpoints/)
- [Manage serving endpoints](https://docs.databricks.com/aws/en/machine-learning/model-serving/manage-serving-endpoints/)
- [Unity Catalog의 모델 (권한 요건)](https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/)
- [Resource limits](https://docs.databricks.com/aws/en/resources/limits)
- [Typed tensor lists and DataFrame outputs for protobuf requests to custom models (Public Preview)](https://docs.databricks.com/aws/en/release-notes/product/2026/november#typed-tensor-lists-and-dataframe-outputs-for-protobuf-requests-to-custom-models-public-preview)
