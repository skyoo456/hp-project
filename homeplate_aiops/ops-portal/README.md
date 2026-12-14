# AIOps API | 장애 기록과 분석

[HomePlate](../../README.md) 운영 포털의 Python·FastAPI 백엔드입니다. [운영 화면](../ops-site/README.md)과 연결해 장애 시점의 데이터를 조회하고 필요할 때만 AI 분석을 요청합니다. 기존 AWS 실습 환경은 종료됐습니다.

## 웹훅 한 건을 따라가기

1. [웹훅 라우터](routers/webhook.py)에서 `POST /webhook/alertmanager` 요청을 받습니다. [스키마](schemas.py)에 따라 한 요청에 여러 알림이 들어올 수 있습니다.
2. [처리 함수](services.py#L111-L262)는 트랜잭션 안에서 개별 알림을 순회합니다. 클러스터·환경·네임스페이스·서비스로 키를 만들고 PostgreSQL에 케이스와 이벤트 이력을 기록합니다. `namespace`나 `service`가 없으면 해당 알림만 건너뜁니다.
3. 같은 요청에서 이미 스냅샷을 만든 케이스이거나 최근 2분 이내 기록이 있으면 자동 수집을 생략합니다. 나머지는 [수집기](collector.py#L254-L285)가 처리 시각 기준 30분 구간을 조회합니다. Prometheus, Loki, Tempo별 결과·상태·오류를 구분해 기록합니다.
4. [케이스 조회](routers/cases.py)의 `GET /cases/{case_id}`로 이력과 최신 스냅샷을 봅니다. `POST /cases/{case_id}/refresh`는 [2분 검사 없이 재수집](services.py#L503-L550)합니다.

## 분석 요청과 주간 리포트

- [스냅샷 분석](routers/snapshots.py) · `POST /snapshots/{snapshot_id}/ai-summary`를 본문 없이 호출하면 스냅샷을 근거로 [Bedrock Claude](bedrock_ai.py)에 분석을 요청합니다. 요약·근거·점검 항목·권고 사항을 저장합니다.
- [운영 현황](routers/summary.py) · 전체 및 계층별 상태를 조회하고 요약을 요청할 수 있습니다.
- [주간 집계](routers/reports.py) · `GET /reports/weekly`는 기본 7일의 이벤트를 집계합니다. `POST /reports/weekly/ai`는 집계와 검색 결과를 바탕으로 하이라이트와 요약을 요청합니다.

### RAG가 관여하는 지점

```mermaid
flowchart TD
    S["저장된 장애 요약"] -->|선택 기능| E["Titan 문서 임베딩"]
    E --> V["PostgreSQL · pgvector"]
    W["주간 집계"] --> Q["Titan 질의 임베딩"]
    Q -->|코사인 거리 검색| V
    V -->|최대 3건| R["주간 분석 프롬프트"]
    W --> R
    R --> B["Bedrock Claude"]
```

[임베딩 함수](bedrock_embed.py)는 1,024차원 벡터만 허용합니다. [저장과 검색 SQL](services.py#L613-L671)은 `<=>` 거리 오름차순으로 정렬합니다. [주간 분석](routers/reports.py#L97-L146)은 검색에 실패하면 유사 사례 없이 계속합니다. 따라서 리포트가 생성돼도 검색이 성공했다는 뜻은 아닙니다. 실제 벡터 저장·검색 성공률과 분석 품질은 미검증입니다.

## 로컬 확인

[Dockerfile](Dockerfile)은 Python 3.13을 사용합니다. 이 폴더에서 가상환경을 활성화하고 실행할 수 있는 명령입니다.

```bash
pip install -r requirements.txt
python -m uvicorn main:app
```

[환경 설정](config.py)은 로컬 `.env`를 읽습니다. 인증 정보는 커밋하지 않습니다.

- **DB** · `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`. PostgreSQL의 `aiops` 스키마와 테이블을 따로 준비해야 합니다. 전체 초기화 SQL은 포함하지 않습니다.
- **수집** · `PROM_URL`, `LOKI_URL`, `TEMPO_URL`, 필요 시 `LOKI_TENANT_ID`와 `APP_LAYER_NAMESPACE`를 지정합니다.
- **분석** · `AWS_REGION`, `BEDROCK_MODEL_ID`와 모델 호출 권한이 필요합니다. 실제 호출은 비용이 발생할 수 있습니다.
- **검색** · `ENABLE_RAG_EMBEDDING`은 요약 임베딩 저장을 제어하며 로컬 기본값은 꺼짐입니다. `EMBED_MODEL_ID`의 로컬 기본값은 Titan v1이고 [EKS 설정](../../homeplate-obs-eks-portfolio-staging/kustomize/base/apps/aiops/02-aiops-backend-config.yaml)은 v2입니다. 모델 출력·DB 열의 차원과 pgvector 설치를 확인해야 합니다.

## Validation

Python 3.12 격리 환경에서 의존성 설치와 컴파일 후 FastAPI TestClient로 `/health`, `/metrics`, `/openapi.json`의 HTTP 200을 확인했습니다. 이 결과로 DB 연결이나 외부 연동 상태를 판단할 수는 없습니다.

3월 16일 기록에서 발화 알림 라벨을 발췌해 공통 라벨을 비우고 DB를 모의 처리했습니다. 아래 입력 조합은 사후 테스트용입니다.

| 입력 | 처리 | 제외 |
| --- | ---: | ---: |
| ArgoCDAppDegraded와 RedisLowHitRatio | 1 | 1 |
| 발화 알림 4건 | 2 | 2 |

DB 대역이 최근 스냅샷이 있다고 응답해 새 수집은 없었습니다. 정상 건은 이벤트 저장 함수 호출까지 확인했습니다. [라우터의 HTTP 400 변환](routers/webhook.py#L23-L31)은 남아 있습니다. 당시 요청 단위, 실제 HTTP 복구, DB 커밋과 최종 패치 단독 작성자는 확인되지 않았습니다.
