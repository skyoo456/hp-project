# HomePlate | 야구 티켓 예매 화면

[팀 프로젝트](../README.md)의 사용자용 Next.js 프론트엔드입니다. 김하늘은 화면 개발에 참여하고 사용자 관측을 연계했습니다. 장애를 다루는 [AIOps 포털](../homeplate_aiops/ops-site/README.md)과는 별도 앱입니다.

## 화면과 데이터 흐름

- [App Router](src/app) · 경기 일정과 예매, 대기열, 결제 화면과 마이페이지를 구성합니다.
- [기능 모듈](src/features) · React와 TypeScript 기반 화면에서 Zustand와 TanStack Query를 사용합니다.
- [API 요청](src/shared/api/http.ts) · Axios 요청 시 [런타임 기본 주소](src/shared/api/client.ts)를 읽어 사용합니다.
- [브라우저 관측](src/lib/rum/README.md) · Faro 이벤트·오류·트레이스와 선택적인 OTLP 메트릭을 구분해 전송합니다.

## 실행 전 설정

AWS 실습 환경은 종료됐습니다. [API 환경 설정](src/app/ApiEnvScript.tsx)에는 이전 서비스 주소가 기본값으로 남아 있으므로 실행 전에 별도 테스트 환경을 지정합니다. 서비스 백엔드와 인증 환경 전체는 공개본에 포함되지 않습니다.

로컬 `.env.local`의 예시입니다. 주소는 직접 준비한 테스트 API와 일치해야 합니다.

```dotenv
API_BASE_URL=http://localhost:8080/api
RUM_ENABLED=false
```

`API_BASE_URL`은 서버가 브라우저에 전달하는 주소입니다. 일부 주석의 `NEXT_PUBLIC_API_BASE_URL`과 다릅니다. [RUM 환경 설정](src/app/RumEnvScript.tsx)도 브라우저에서 읽으므로 인증 키를 넣지 않습니다.

## 확인 범위

```bash
npm ci --ignore-scripts
npx --no-install tsc --noEmit
```

이 디렉터리의 복사본에서 Node.js 24로 설치와 타입 검사를 통과했습니다. `npm run lint`는 ESLint 9가 구성 파일을 찾지 못해 중단됐습니다.

테스트 API를 준비한 뒤 `npm run dev`로 개발 서버를 시작할 수 있습니다. 이번 검수에서는 전체 빌드, 로그인과 예매 완료, 외부 수집기 전송을 재검증하지 않았습니다.
