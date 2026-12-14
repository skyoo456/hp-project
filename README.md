# HomePlate | 인프라 운영

야구 티켓 예매 서비스에서 **알림이 발생한 시점의 메트릭·로그·트레이스를 함께 볼 수 있도록** 관측 환경과 AIOps 운영 포털을 구축했습니다.

[개인 포트폴리오](https://canva.link/9jktx7o0xcv9alo) · [팀 발표자료](https://canva.link/t2r2rj1znyvojxf) · [장애 대응 3건](#troubleshooting) · [코드](#repository)

**2025.12.08 – 2026.03.03** · Cloud DX Academy · 5인 팀 · 296시간 · 우수상

> AWS 실습 환경은 종료됐습니다. 이 저장소는 팀 프로젝트 중 제가 참여한 부분과 종료 후 개선 기록을 모은 포트폴리오입니다. 과거 배포 주소는 데모로 제공하지 않습니다.

## 담당 범위 | 김하늘

- **관측 환경 구축 전담** — 온프레미스 6노드 Kubernetes에서 서비스별 수집 대상을 연결하고, AWS EKS에 맞춰 관측 환경을 다시 구성했습니다.
- **알림 관리** — Prometheus 규칙을 7개 영역으로 분류하고 Alertmanager에서 심각도별 전달과 중복 통지 억제를 설정했습니다.
- **AIOps 포털 개발 전담** — 웹훅으로 장애 이력을 관리하고 관측 자료를 자동으로 모았습니다. 운영자는 원본과 AI 요약을 함께 확인할 수 있습니다.
- **예매 프론트엔드 개발 참여** — 팀이 구축한 예매 서비스의 Next.js 화면 개발에 참여했습니다. 클러스터 구축, 백엔드, 인증과 배포는 팀 전체의 작업 범위입니다.

## Troubleshooting

### 01. 기존 Pod가 정상인데 Grafana 업데이트가 멈춘 이유

**현상** · 2월 23일 온프레미스에서 Helm은 `deployed`, 기존 Pod는 3/3이었지만 새 롤아웃은 진행 기한을 초과했습니다.

**분석** · 새 ReplicaSet의 `FailedCreate` 이벤트에서 네임스페이스 ResourceQuota 초과를 확인했습니다. 판단 기준은 컨테이너의 메모리 제한값 합계였습니다.

| 기존 합계 | 새 Pod 추가분 | 한도 | 초과분 |
| ---: | ---: | ---: | ---: |
| 27,904 Mi | 6,144 Mi | 32,768 Mi | **1,280 Mi** |

**조치** · `limits.memory` 한도를 32Gi에서 40Gi로 올리고 롤아웃을 재시작했습니다.

**검증** · 당시 작업 기록에서 새 ReplicaSet Ready 1/1, 새 Pod의 컨테이너 3/3 Ready를 확인했습니다. 당시 온프레미스 매니페스트와 터미널 원본은 공개본에 없습니다. [EKS의 Grafana 설정](homeplate-obs-eks-portfolio-staging/helm/kps/kps-values.yaml#L35)은 환경 비교용입니다.

### 02. Prometheus에 등록된 Jenkins가 계속 down으로 표시된 이유

**현상** · 3월 6일 EKS에서 Jenkins가 수집 대상으로 보였지만 `up=0`이었고 메트릭 경로가 HTTP 403을 반환했습니다.

**분석** · 대상 발견은 끝났지만 메트릭 요청이 거부됐습니다. 수집 경로와 인증 설정을 나눠 확인했습니다.

**조치** · ServiceMonitor에 Kubernetes Secret의 사용자명과 비밀번호 키를 참조하는 Basic Auth 설정을 적용했습니다.

**검증** · 두 경로 `/prometheus`, `/prometheus/`에서 HTTP 200과 `up{job="jenkins"} = 1`을 확인했습니다. 3월 16일 12시 31분 KST 후속 기록에서도 `health=up`, `lastError=""`, 수집 주기 1분이었습니다. 두 확인 모두 팀 프로젝트 종료 후에 진행했습니다.

[Secret 생성 설정](homeplate-obs-eks-portfolio-staging/kustomize/overlays/prod/kustomization.yaml#L10-L34) · [공통 Basic Auth 템플릿](homeplate-obs-eks-portfolio-staging/helm/hp-monitors/templates/servicemonitor.yaml#L30-L37) · [JenkinsDown 규칙](homeplate-obs-eks-portfolio-staging/kustomize/base/prometheusrule/00-prometheusrule-all.yaml#L725-L735)

당시 Jenkins 전용 패치 원본은 공개본에 없습니다.

### 03. 필수 라벨이 빠진 알림만 제외하기

**현상** · 3월 16일 수집 기록에 케이스 키를 만들 수 없는 알림이 있었습니다.

**분석** · 알림별 라벨과 공통 라벨에서 `namespace` 또는 `service`를 찾지 못하면 `CaseKeyValidationError`가 발생합니다.

**조치** · 공개 코드에서는 알림별로 예외를 잡아 제외 건수를 올리고 다음 알림을 처리합니다. 다른 DB 오류까지 무시하는 구조는 아닙니다.

**검증** · 수집 기록에서 고른 라벨과 모의 DB로 사후 재실행했습니다. 혼합 입력 2건 중 1건은 이벤트 저장 함수까지 도달했고 1건은 제외됐습니다. 실제 DB 저장, 운영 HTTP 400 → 200 복구, 최종 패치의 개인 단독 작성 여부는 확인되지 않았습니다.

[키 검증과 개별 처리](homeplate_aiops/ops-portal/services.py#L86-L138) · [라우터의 400 변환](homeplate_aiops/ops-portal/routers/webhook.py#L23-L31) · [검증 조건](homeplate_aiops/ops-portal/README.md#validation)

## 온프레미스에서 EKS로

처음에는 기존 설정을 재사용하려 했습니다. 하지만 저장소, 워크로드 배치, 수집 대상이 달라 기존 매니페스트를 그대로 적용하기 어려웠습니다. **어떤 신호를 확인할지는 유지하고, 수집 경로와 리소스 설정을 다시 구성했습니다.**

| 구분 | 온프레미스 | AWS EKS |
| --- | --- | --- |
| 배치 | 제어 노드 1대와 워커 5대 | 관측용 노드 풀과 배치 조건 |
| 저장소 | MinIO, Longhorn | S3, EBS gp3 |
| 수집 | Exporter, ServiceMonitor | 클러스터 메트릭과 CloudWatch 지표 연계 |

온프레미스에서는 담당 팀원과 수집 포트와 연동 조건을 맞추고 외부 Exporter **7개**의 수집 상태를 검증했습니다. HAProxy 2개, MariaDB 2개, Redis 3개입니다. EKS 공개본은 [Helm 설정](homeplate-obs-eks-portfolio-staging/helm)과 [Kustomize 리소스](homeplate-obs-eks-portfolio-staging/kustomize)로 나눴습니다.

## 관측과 알림

Prometheus가 메트릭을 수집하고 알림 규칙을 평가합니다. Grafana는 세 데이터 소스를 조회해 보여 줍니다. 브라우저의 Faro 이벤트와 트레이스는 [Alloy](homeplate-obs-eks-portfolio-staging/helm/alloy/alloy-collector-values.yaml)를 거쳐 각각 Loki와 Tempo로 전달됩니다.

```mermaid
flowchart TD
    P["Prometheus"] -->|규칙 평가 결과| A["Alertmanager"]
    A -->|심각도별 통지| S["Slack"]
    A -->|Webhook| W["FastAPI"]
    G["Grafana"] -->|메트릭 조회| P
    G -->|로그 조회| L["Loki"]
    G -->|트레이스 조회| T["Tempo"]
```

[Grafana 대시보드 8개](homeplate-obs-eks-portfolio-staging/kustomize/base/grafana/dashboards)는 Overview와 7개 영역별 화면으로 구성했습니다. [사용자 정의 규칙 131개](homeplate-obs-eks-portfolio-staging/kustomize/base/prometheusrule/00-prometheusrule-all.yaml)는 공개된 기본 설정 기준으로 Warning 51개, Critical 80개입니다. [영역별 지표와 집계 기준](homeplate-obs-eks-portfolio-staging/README.md)을 함께 정리했습니다.

[Alertmanager 설정](homeplate-obs-eks-portfolio-staging/infra/alertmanager/01-alertmanagerconfig.yaml)에서 `layer`가 있는 알림은 클러스터·환경·계층·구성 요소·심각도로 묶습니다. 처음 30초를 기다리고, 그룹 변경 통지는 5분, 반복 통지는 2시간 간격으로 설정했습니다. 같은 `cluster`, `environment`, `layer`, `component` 조합에 Critical이 있으면 Warning 통지를 억제합니다. 두 심각도의 Slack 채널을 구분하고 발화와 해제 상태를 웹훅에도 전달합니다.

## AIOps 운영 포털

**자동 수집**과 **운영자가 요청하는 분석**을 분리했습니다. AI 응답을 기다리지 않고도 당시 관측 자료와 수집 실패 여부를 확인할 수 있습니다.

```mermaid
flowchart TD
    W["Alertmanager Webhook"] --> C["FastAPI · 케이스"]
    C -->|이력 저장| D["PostgreSQL"]
    C -->|수집 조건 충족| S["최근 30분 수집"]
    S -->|조회| O["관측 API"]
    S -->|결과와 오류 저장| D
    U["Next.js · 운영자"] -->|분석 요청| B["분석 API"]
    B -->|조회 및 저장| D
    B -->|호출| M["Bedrock Claude"]
    M -->|요약| B
```

1. **장애 이력** · [웹훅 처리](homeplate_aiops/ops-portal/services.py#L111-L262)에서 클러스터·환경·네임스페이스·서비스로 케이스를 식별합니다. 같은 케이스에 최근 2분 이내 스냅샷이 있으면 자동 수집을 건너뜁니다.
2. **원본과 분석** · [수집기](homeplate_aiops/ops-portal/collector.py#L254-L285)가 소스별 결과와 오류를 반환합니다. 운영자가 [분석을 요청](homeplate_aiops/ops-portal/routers/snapshots.py#L25-L125)하면 스냅샷을 바탕으로 Claude가 요약과 점검 항목을 생성합니다.
3. **주간 리포트** · [주간 집계와 AI 요약](homeplate_aiops/ops-portal/routers/reports.py#L97)은 유사 사례를 최대 3건까지 문맥에 추가합니다. Titan 임베딩과 pgvector 코사인 거리 검색을 연결했으며, 검색에 실패하면 사례 없이 요약을 시도합니다. **실제 검색 성공과 분석 품질 개선은 미검증**입니다.

실습 당시 화면은 [개인 포트폴리오](https://canva.link/9jktx7o0xcv9alo) 5쪽의 Grafana, 8쪽의 운영 포털, 9쪽의 장애 대응 기록에서 볼 수 있습니다.

## Repository

| 문서 | 확인할 내용 |
| --- | --- |
| [EKS 관측 설정](homeplate-obs-eks-portfolio-staging/README.md) | 수집 대상, 대시보드, 알림 정책 |
| [운영 API](homeplate_aiops/ops-portal/README.md) | Python, FastAPI, PostgreSQL, Bedrock, RAG |
| [운영 화면](homeplate_aiops/ops-site/README.md) | Next.js, Keycloak, 케이스 조회와 리포트 |
| [예매 서비스 화면](homeplate_frontend/README.md) | Next.js, TypeScript, Faro RUM |

팀 서비스 백엔드 전체와 실습용 인증 정보는 실행 패키지로 제공하지 않습니다. 규칙 수는 실제 발화 건수와 다르며, 종료된 환경의 가용성이나 처리 성능을 나타내지 않습니다.
