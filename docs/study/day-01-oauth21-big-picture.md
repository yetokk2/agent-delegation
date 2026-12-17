# Day 01. OAuth 2.1 큰 그림: 역할, 흐름, 토큰

- 읽은 자료: OAuth 2.1 draft (draft-ietf-oauth-v2-1) §1
- 프로젝트 연결: agent-delegation의 `agent/`, `auth-server/`, `resource-server/` 모듈

## 1. 왜 OAuth인가

에이전트에게 사용자 비밀번호를 주면 예약 말고도 모든 일을 할 수 있고, 회수하려면 비밀번호를 바꿔야 한다.
OAuth는 비밀번호 대신 "이 일만, 이 기간만" 쓸 수 있는 토큰을 준다.

## 2. 역할 4개

| 역할 | agent-delegation | 하는 일 |
|---|---|---|
| Resource Owner | 사용자 | 권한의 주인. 위임을 승인한다 |
| Client | `agent/` (예약 에이전트) | 사용자 대신 API를 부른다. 토큰은 열지 않고 전달만 한다 |
| Authorization Server | `auth-server/` | 사용자를 확인하고 승인을 받아 토큰을 만들고 서명한다 |
| Resource Server | `resource-server/` | 토큰을 검사하고 예약 API를 처리한다 |

## 3. Authorization Code + PKCE 흐름

```text
 User      AS        Agent     RS
 |         |<---1----|         |
 |<---2----|         |         |
 |----3--->|         |         |
 |         |----4--->|         |
 |         |<---5----|         |
 |         |----6--->|         |
 |         |         |----7--->|
 |         |         |         | 8
 |         |         |<---9----|
```

1. Agent → AS: `/authorize` 요청 (`code_challenge` 포함)
2. AS → User: 로그인·승인 화면
3. User → AS: 로그인하고 승인 (비밀번호는 AS에만 입력)
4. AS → Agent: `code` 전달 (302 redirect)
5. Agent → AS: `POST /token` (`code` + `code_verifier`)
6. AS → Agent: `access_token`(JWT), `refresh_token`, `expires_in`, `scope`
7. Agent → RS: `Authorization: Bearer <access_token>`
8. RS: 서명, `exp`, `aud`, `scope` 검사
9. RS → Agent: 처리 결과

## 4. grant 3종류

| grant | 쓰는 때 | 흐름 | 토큰의 주체 |
|---|---|---|---|
| Authorization Code + PKCE | 사용자가 일을 맡길 때 | 1~6 전체 | 사용자 |
| Refresh Token | access token 만료 시 | 5~6만 (`refresh_token` 제출) | 처음 위임한 사용자 |
| Client Credentials | 사용자 없이 에이전트 자신의 일 | 5~6만 (에이전트 자신의 인증) | 에이전트 |

- PKCE: `code_challenge = BASE64URL(SHA-256(code_verifier))`. code를 가로채도 verifier가 없으면 5번을 통과 못 한다.
- Client Credentials 토큰에는 "누구를 대신하는지"가 없다. 이 빈칸은 2주차 Token Exchange(RFC 8693)에서 다룬다.

## 5. access token과 refresh token

| | access token | refresh token |
|---|---|---|
| 보내는 곳 | RS만 (7번) | AS만 (5번) |
| 용도 | API 호출 | 새 access token 발급 |
| 수명 | 짧다 (분~1시간) | 길다 (일~주), 위임 회수 시 종료 |
| 형식 | RS가 읽으므로 JWT가 흔하다 | AS만 보므로 보통 무작위 문자열 |
| 새면 | 만료까지만 악용 | 새 토큰을 계속 발급 가능 → 회전(rotation) |

둘로 나누는 이유는 회수다. JWT access token은 RS가 혼자 검사하므로 중간에 끊기 어렵다.
그래서 access token은 짧게 두고, 오래 가는 위임은 AS가 쥔 refresh token으로 관리한다.

## 6. JWT access token

- `헤더.내용.서명` 세 조각. 헤더와 내용은 base64url(암호화 아님), 서명은 AS의 개인 키로 만든다.
- 내용을 고치면 서명이 맞지 않으므로 에이전트가 scope를 늘릴 수 없다.
- RS는 AS의 공개 키(JWKS)로 서명을 확인한 뒤 `exp`, `aud`, `scope`를 본다.

```json
{
  "iss": "https://auth-server.example",
  "sub": "user-123",
  "client_id": "booking-agent",
  "aud": "https://resource-server.example",
  "scope": "booking:write",
  "exp": 1797494400
}
```

## 7. OAuth 2.0 → 2.1 변경점

- PKCE 필수
- redirect URI 정확히 일치
- Implicit grant 삭제
- Resource Owner Password Credentials grant 삭제
- access token을 URL query에 싣지 않는다 (헤더로만)
- public client의 refresh token은 sender-constrained 또는 회전

## 8. 원문 핵심 문장

1. "Unlike access tokens, refresh tokens are intended for use only with authorization servers and are never sent to resource servers." (§1.3.2)
   - 액세스 토큰과 달리 / 리프레시 토큰은 / 오직 인가 서버와 쓰도록 의도되며 / 리소스 서버로는 결코 보내지지 않는다
2. "The string is considered opaque to the client, even if it has a structure." (§1.4)
   - 그 문자열은 / 클라이언트에게 불투명한 것으로 간주된다 / 설령 구조를 가지고 있더라도
   - 에이전트는 토큰을 열어 판단하지 않고 그대로 전달한다. 만료·권한은 토큰 응답의 `expires_in`, `scope`를 쓴다.
3. "Specifically, features not specified in OAuth 2.0 core, such as PKCE, are required in OAuth 2.1." (§1.8)
   - 구체적으로 / OAuth 2.0 핵심 명세에 없던 기능들이 / PKCE 같은 / OAuth 2.1에서는 필수다

## 9. 용어

- **grant**: 토큰을 받을 자격을 AS에 증명하는 방법
- **opaque**: 클라이언트는 토큰 내부를 해석하지 않는다
- **bearer**: 가진 사람이면 누구나 쓸 수 있는 토큰. 짧은 만료, `aud` 제한, 헤더 전송으로 위험을 줄인다
- **PKCE**: code를 받은 클라이언트와 토큰을 교환하러 온 클라이언트가 같은지 확인하는 장치

## 10. 확인 질문

Q. 사용자가 "10만 원 넘는 예약은 하지 마"라고 맡겼다. 이 한도를 토큰에 적고 서명하는 건 누구인가?

A. auth-server. 사용자는 한도를 정해 승인하고, auth-server가 그 내용을 토큰에 적어 서명하며(6번), resource-server가 검사한다(8번).
에이전트가 한도를 적을 수 있다면 스스로 늘릴 수 있으므로 안 된다.

## 11. 구현으로 이어질 것

- `auth-server`: 위임 한도를 토큰 클레임으로 넣고 서명 (형식은 2주차 RFC 9396 `authorization_details` 검토)
- `resource-server`: 서명·`exp`·`aud`·`scope`·한도 검사, 실패 시 401/403
- `agent`: 토큰을 열지 않고 전달, `expires_in` 기준으로 갱신, refresh token은 AS에만
