# HomePlate | EKS 관측 설정

[HomePlate](../README.md)에서 담당한 관측 환경 중 **AWS EKS용 설정**을 모았습니다. 실습은 종료됐으며, 온프레미스 클러스터와 EKS 전체를 생성하는 코드는 포함하지 않습니다.

## 신호가 모이는 경로

- **Metrics** · [ServiceMonitor와 PodMonitor](kustomize/base/monitors)로 수집 대상을 지정했습니다. [Exporter](kustomize/base/exporters)와 [YACE](helm/yace/values-yace.yaml)를 통해 데이터베이스 및 CloudWatch 지표도 연결했습니다.
- **Logs와 Traces** · [Alloy 로그 수집](helm/alloy/alloy-logs-values.yaml)은 Loki로, [OTLP 수집](helm/alloy/alloy-collector-values.yaml)은 트레이스를 Tempo로 전달합니다.
- **RUM** · [예매 화면의 Faro](../homeplate_frontend/src/lib/rum/README.md)에서 오는 로그와 트레이스를 Alloy가 나눠 전달합니다. 별도의 OTLP 메트릭 경로는 Prometheus remote write로 이어집니다.

## 어떤 지표를 먼저 볼 것인가

[Overview](kustomize/base/grafana/dashboards/00_overview.json)에서 이상 영역을 찾고 아래 대시보드로 이동합니다. 마지막 열은 각 영역의 사용자 정의 알림 규칙 수입니다.

| 영역 | 확인할 신호 | 규칙 |
| --- | --- | ---: |
| [Infrastructure](kustomize/base/grafana/dashboards/01_infrastructure.json) | 노드와 Pod 상태, PVC | 18 |
| [Platform](kustomize/base/grafana/dashboards/02_platform.json) | ALB 오류·지연, Istio | 12 |
| [Delivery](kustomize/base/grafana/dashboards/03_delivery.json) | Jenkins 대기열, Argo CD | 15 |
| [Observability](kustomize/base/grafana/dashboards/04_observability.json) | 수집 대상과 관측 도구 상태 | 22 |
| [Data](kustomize/base/grafana/dashboards/05_data.json) | RDS, MariaDB, Redis | 34 |
| [Application](kustomize/base/grafana/dashboards/06_application.json) | 가용성, HTTP 오류와 지연 | 27 |
| [UX](kustomize/base/grafana/dashboards/07_ux.json) | 브라우저 이벤트와 예외 | 3 |

[대시보드 등록 목록](kustomize/base/grafana/kustomization.yaml)에는 Overview 포함 8개가 있습니다. 예를 들어 Delivery에서 Jenkins 상태가 비정상이면 먼저 타깃이 발견됐는지, 다음으로 마지막 수집 오류가 있는지 확인합니다. `up == 0`만으로는 시계열 자체가 사라진 경우를 찾기 어렵습니다.

## 알림 규칙과 전달 정책

[기본 규칙 파일](kustomize/base/prometheusrule/00-prometheusrule-all.yaml)에서 `alert` 항목 131개를 확인했습니다. [AlertmanagerConfig](infra/alertmanager/01-alertmanagerconfig.yaml)는 그룹화와 전달, 억제를 담당합니다.

- `layer`가 있으면 `cluster`, `environment`, `layer`, `component`, `severity`로 그룹화합니다. 기본 경로의 그룹 키는 `cluster`, `namespace`, `alertname`, `severity`입니다.
- Warning 51개와 Critical 80개를 서로 다른 Slack 수신 설정으로 보냅니다. 동일한 클러스터·환경·계층·구성 요소에서 Critical이 활성화되면 Warning 통지를 억제합니다.
- 두 수신 설정 모두 발생·해제 웹훅을 보냅니다. [포털의 필수 라벨 검사](../homeplate_aiops/ops-portal/services.py#L86-L138)는 수신 후에 이뤄집니다.

### 집계 기준과 차이

[archive의 라벨 보완본](archive/00-prometheusrule-all.with-namespace-service.yaml)은 132개로, 기본 파일보다 `AlbElb5xxRateWarning`이 1개 더 있습니다. 기본 파일에는 개별 규칙의 고정 라벨로 `namespace`와 `service`가 명시되지 않았습니다. 쿼리 결과에서 라벨을 물려받을 수도 있어 실제 누락 여부는 발화 데이터로 확인해야 합니다. 보완본의 배포 여부는 확인하지 못했습니다.

다음 명령은 이 디렉터리에서 실행하는 읽기 전용 점검입니다. Python과 PyYAML이 필요합니다.

```bash
python - <<'PY'
from collections import Counter
from pathlib import Path
import yaml

base = Path("kustomize/base")
folder = base / "prometheusrule"
path = next(folder.glob("00*"))
text = path.read_text("utf8")
rules = []
for doc in yaml.safe_load_all(text):
    groups = doc["spec"]["groups"]
    for group in groups:
        for r in group["rules"]:
            if "alert" in r:
                rules.append(r["labels"])
print(len(rules))
for key in ("severity", "layer"):
    values = [r[key] for r in rules]
    counts = Counter(values)
    print(counts)

PY
```

## 재현에 필요한 조건

[Helm](helm)은 차트와 values, [Kustomize base](kustomize/base)는 앱·수집 대상·대시보드·규칙을 담습니다. [infra](infra)의 Alertmanager와 외부 시크릿 설정은 별도 리소스입니다. [prod 오버레이](kustomize/overlays/prod/kustomization.yaml)는 공개본에 없는 인증용 env 파일을 요구합니다. 대상 클러스터의 CRD, 스토리지, IAM과 인증 설정 없이 전체 배포할 수 없습니다. 이번 검증은 파일 집계와 설정 대조까지 진행했습니다.
