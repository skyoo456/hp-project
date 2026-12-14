# 브라우저 관측 | Grafana Faro

[예매 화면](../../../README.md)에서 사용자 동작, 오류와 트레이스를 수집하는 모듈입니다. 과거 AWS 수집 주소를 사용하는 실습은 종료했습니다.

## 설정과 처리 순서

1. [런타임 설정](../../app/RumEnvScript.tsx)과 [설정 조회](config.ts)가 `RUM_ENABLED`, `RUM_ENDPOINT`, `RUM_APP_NAME`, `RUM_ENV`, `RUM_CLUSTER`, `RUM_SAMPLE_RATE`를 전달합니다. 테스트 수집기 주소를 준비할 때까지 수집을 끕니다.
2. [Faro 초기화](client.ts)와 [경로 처리](route.ts), [이벤트 정의](events.ts)가 브라우저 동작을 기록합니다. [오류 정규화](errors.ts)와 [필드 필터링](sanitize.ts)을 함께 확인합니다.
3. [메트릭 모듈](metrics.ts)은 `RUM_OTLP_METRICS_ENDPOINT`를 설정한 경우 별도 OTLP HTTP 경로로 페이지 조회, UI 오류, FCP와 TTFB를 전송합니다. [Alloy 수집 설정](../../../../homeplate-obs-eks-portfolio-staging/helm/alloy/alloy-collector-values.yaml)에서 로그·트레이스와 메트릭의 전달 경로를 확인할 수 있습니다.

## 테스트 체크리스트

- 통제된 테스트 API와 수집기를 지정하고 브라우저 네트워크 탭에서 전송 대상과 응답을 확인합니다.
- API 요청의 추적 헤더는 허용한 대상에만 전달되는지, 교차 출처 요청과 CORS 설정이 맞는지 확인합니다.
- 수집 본문에 인증값, 쿠키, 실제 사용자 정보, 쿼리 문자열이나 주문 식별자가 남지 않는지 검사합니다. [초기 설계 문서](../../../docs/observability-frontend.md)의 요구사항과 실제 전송 결과를 구분합니다.

이번 검수에서는 설정과 코드 경로를 대조했습니다. 실습 당시의 모든 요청 본문과 개인정보 필터링 결과는 확인하지 못했습니다.
