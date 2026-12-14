# AIOps 운영 포털 | Next.js

[HomePlate](../../README.md)의 운영자가 장애 이력과 근거 데이터를 살펴보는 화면입니다. Next.js 16, React 19, TypeScript, Recharts와 Auth.js를 사용합니다. AWS 실습 환경은 종료됐습니다.

## 화면별로 확인할 수 있는 내용

- [Home](src/app/page.tsx) · 열린 케이스와 계층별 상태를 확인하고 스냅샷 갱신이나 AI 요약을 요청합니다.
- [Cases](src/app/cases/page.tsx) · 조건에 맞는 케이스를 찾고 [상세 화면](src/app/cases/%5Bid%5D/page.tsx)에서 메트릭·로그·트레이스·이벤트와 AI 분석을 비교합니다.
- [Weekly report](src/app/reports/weekly/page.tsx) · 기간별 집계를 확인하고 AI 하이라이트 생성을 요청합니다.

실제 화면은 [포트폴리오 8쪽](https://canva.link/9jktx7o0xcv9alo)에서 확인할 수 있습니다. 분석은 [FastAPI 백엔드](../ops-portal/README.md)가 수행합니다.

## 실행 조건

[환경 변수 예시](.env.example)는 항목을 확인하는 용도입니다. 과거 도메인을 복사하지 말고 별도 테스트 환경의 값을 `.env.local`에 설정합니다.

- [인증](AUTH.md) · `AUTH_SECRET`, `KEYCLOAK_ISSUER`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`, `NEXTAUTH_URL`. 테스트용 Keycloak 클라이언트와 허용된 콜백 주소가 필요합니다.
- [API 클라이언트](src/lib/api.ts) · `NEXT_PUBLIC_API_BASE_URL`을 지정하지 않으면 `/api`를 사용합니다. 과거에는 [Istio VirtualService](../../homeplate-obs-eks-portfolio-staging/kustomize/base/apps/aiops/07-aiops-virtualservice.yaml)가 인증 경로를 Next.js로, 나머지 API를 FastAPI로 분기했습니다. 로컬에서는 같은 경로를 중계하거나 백엔드의 기본 URL을 지정하고 CORS를 맞춰야 합니다. 공개 변수에 비밀값을 넣지 않습니다.

## 로컬 점검

이 폴더에서 Node.js와 npm으로 실행합니다. 예매 프론트엔드와 기본 포트가 같으므로 각각 따로 실행하거나 포트와 인증 설정을 함께 조정합니다.

```bash
npm ci --ignore-scripts
npx --no-install tsc --noEmit
npm run lint
```

Node.js 24 격리 환경에서 의존성 설치와 타입 검사를 통과했습니다. ESLint에서는 오류 5개와 경고 7개가 남았습니다. 주된 오류는 effect 안에서의 동기 상태 변경과 빈 인터페이스입니다.

환경을 준비한 뒤 `npm run dev`로 시작해 로그인, 케이스 조회, 상세 탭 전환을 순서대로 점검할 수 있습니다. 이번 검수에서는 실제 로그인, 전체 빌드와 외부 API 호출을 검증하지 않았습니다.
