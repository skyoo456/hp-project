# 운영 포털 인증 경로

[운영 포털 설정으로 돌아가기](README.md)

1. [Auth.js 설정](src/auth.ts)이 Keycloak 공급자와 JWT 세션을 구성합니다.
2. [미들웨어](src/middleware.ts)는 인증 경로와 정적 자원을 제외하고 세션을 확인합니다. `/api/auth`는 로그인 과정의 반복 리다이렉트를 피하도록 분리합니다.
3. [인증 라우트](src/app/api/auth/%5B...nextauth%5D/route.ts)가 인증 요청을 처리합니다. [헤더](src/components/AppHeader.tsx)에서 로그인 상태를 확인할 수 있습니다.

## 테스트 환경 설정

[환경 변수 목록](.env.example)에서 이름만 참고합니다. AWS 실습 환경과 당시 인증 주소는 더 이상 데모로 사용하지 않습니다.

- `NEXTAUTH_URL`은 현재 테스트 포털의 외부 기준 주소로 설정합니다. Keycloak 클라이언트에 이 주소의 `/api/auth/callback/keycloak` 경로를 등록합니다.
- `KEYCLOAK_ISSUER`는 테스트 realm의 issuer입니다. 해당 클라이언트의 ID와 비밀값은 각각 `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`에 설정합니다.
- `AUTH_SECRET`은 테스트 환경 전용 값으로 생성하고 서버에서만 관리합니다. 현재 소스는 `trustHost: true`이므로 프록시 구성과 전달 호스트를 점검합니다.

로그인 전 보호 페이지 접근, 콜백 후 세션, 로그아웃 후 재접근이 확인 대상입니다. 이번 문서 검수에서 Keycloak 연동은 재실행하지 않았습니다. 화면의 로그인 처리만으로 별도 백엔드 API 접근 통제까지 검증할 수 없습니다.
