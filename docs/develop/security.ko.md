# 샌드박스 및 보안

VINEYARD가 서드파티 플러그인 코드를 격리하는 방식 — 스테이징된 그래프 쓰기, 제한된 Web Worker 샌드박스, 호스트 이그레스 허용 목록, 계정별 비밀값 관리를 다룹니다.

## 그래프 쓰기는 즉시 반영되지 않고 스테이징됩니다 {#graph-writes-are-staged-not-applied}

`ctx.graph` 읽기는 라이브 그래프에서 수행되며, 생성·수정·삭제는 실행별 **변경 세트(change set)**에 쌓입니다. 분석가가 항목을 검토하고 본인 계정으로 **Apply**를 누르기 전까지 프로젝트는 변경되지 않습니다. 각 항목은 독립적으로 적용(`applied` / `skipped` / `failed`)되므로 공동작업자의 동시 편집으로 전체 배치가 실패하지 않습니다. 대량 삭제(`deleteNodes`, `deleteEdges`)도 엔티티별 검토 항목으로 스테이징됩니다.

유일한 예외는 AI 에이전트가 **Apply automatically** 설정으로 실행한 플러그인입니다. 이 경우에도 삭제·덮어쓰기 변경 세트, 독립 검증 보류 항목, 실패하거나 의존성이 걸린 변경 세트는 여전히 검토를 위해 멈춥니다([AI 에이전트 — 검토 및 적용](../guide/ai-agent.md#review-and-apply) 참고). Run plugins 패널에서 직접 실행한 작업은 항상 수동 승인이 필요합니다.

## Web Worker 샌드박스 {#the-web-worker-sandbox}

각 플러그인은 아래 제약이 걸린 전용 모듈 Web Worker에서 실행됩니다.

- **DOM·`window` 없음:** 계정 토큰, 쿠키, 세션 데이터에 접근할 수 없습니다.
- **사이트 스토리지 차단:** `localStorage`, `sessionStorage`, IndexedDB, Cache Storage, `BroadcastChannel`, `navigator.storage`, Web Locks, 서비스 워커가 차단(`undefined` 또는 `SecurityError`)되며 `URL.createObjectURL`도 거부됩니다(`Blob`은 사용 가능). 스토리지 차단을 적용할 수 없는 브라우저에서는 플러그인 실행이 거부됩니다.
- **직접 네트워크 없음:** `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, 중첩 `new Worker`가 모두 거부됩니다. 모든 외부 통신은 메인 스레드의 **HostBridge**(`ctx.net.fetch`, `ctx.service`, 데스크탑의 `ctx.net.probe`)를 거쳐야 합니다.
- **동적 코드 로드 차단:** 외부 `import()`, `eval`, `new Function`, WebAssembly 컴파일이 거부됩니다. 호스트는 모듈 바이트를 워커에 넘기기 전에 `registry/approved-*.json`의 SHA-256 다이제스트와 대조합니다([검증](publishing.md#verification) 참고).

!!! warning "`vite dev`는 네트워크·`import()` 차단을 적용하지 않습니다"
    스토리지 차단은 개발 빌드에도 적용되지만 네트워크·동적 로드 차단은 빌드/패키징된 앱에서만 강제됩니다. HTTP 호출은 항상 `ctx`를 사용하고 모든 의존성을 단일 파일로 번들링하세요.

## 이그레스 허용 목록 {#egress}

모든 `ctx.net.fetch` 호출은 전송 전에 호스트에서 `scopes.network` 및 분석가가 설정한 `scopes.network_configurable` 주소와 대조됩니다.

| 규칙 | 적용 |
|---|---|
| **파싱된 출처** (스킴, 호스트, 포트) | 정확히 일치해야 합니다. |
| **경로 접두사** | 경로 세그먼트 단위로 일치합니다(`/v1`은 `/v1/search` 허용, `/v1beta` 거부). |
| **HTTP 메서드** | `methods`에 포함되어야 합니다(빈 배열이면 5개 메서드 모두 허용). |
| **설정형 URL** | 같은 플러그인의 `url` 설정 키에서 와야 하며, 허용 스킴(`https` 기본, 웹에서는 `localhost` 외 `http` 차단)을 쓰고 자격 증명·쿼리·프래그먼트가 없어야 합니다. |
| **VINEYARD 백엔드 출처** | 매니페스트나 설정과 무관하게 항상 거부됩니다. |

요청은 **쿠키 없이** `referrerPolicy: "no-referrer"`로 전송되며 실행 취소 시 중단됩니다. 플러그인이 설정한 헤더(`Authorization` 포함)는 그대로 전달되며, 헤더나 본문이 있는 요청은 3xx 리다이렉트를 따라가지 않습니다.

### 데스크탑 CORS 및 사설망 {#desktop}

데스크탑 앱에서는 선언된 `network` 및 `network_configurable` 엔드포인트에 CORS 헤더 없이도 접근할 수 있습니다. 단, **`localhost`·루프백·사설망 주소**(또는 그 주소로 해석되는 호스트명)는 예외이며, 분석가가 **Desktop Settings → Additional trusted origins**에 출처를 명시적으로 추가(제거할 때까지 모든 프로젝트에 적용)하지 않으면 CORS 헤더가 필요합니다.

CORS가 완화된 플러그인 출처 요청은 응답 IP를 검사하기 위해 HTTP 캐시를 우회합니다(내장 AI 제공자나 추가 신뢰 출처는 캐시 유지). 프록시 환경에서는 호스트명 IP 검사가 프록시 주소를 보게 되며, IPv6 ULA(`fc00::/7`)는 호스트명 검사에서 제외됩니다.

`ctx.net.probe`(`web_probe`, 데스크탑 전용)는 임의의 공개 호스트에 익명 단일 요청을 보내며 루프백·사설망 차단, 자격 증명 제거, 리다이렉트 미추적을 강제합니다.

## 비밀값 처리 {#secret-handling}

- **`secret: true`인 `scopes.config`:** 입력 필드(Run plugins 설정 및 **Settings → Keys & Secrets**)를 마스킹하고 작업 기록·AI 대화 기록에서 제외합니다. 값은 API 호출을 위해 선언한 플러그인의 `ctx.config[key]`로 전달됩니다.
- **팩 내 키 공유:** 같은 Plugin Pack 안에서 동일한 키를 선언하고 동일한 네트워크 출처 집합(`network_configurable` 키 포함)을 호출하는 멤버들은 저장된 값 하나를 공유합니다. 각 플러그인은 여전히 본인 매니페스트에 선언한 키만 받습니다.
- **저장 및 계정 분리:** 로그인 계정별로 분리 저장됩니다. 데스크탑은 OS 키체인 암호화(암호화 불가 환경은 세션 한정), 브라우저는 탭 세션 한정이며 계정 삭제 시 키도 삭제됩니다(기기 내 VINEYARD 계정 분리 목적이며 OS 접근 통제는 아닙니다).
- **그 외 위치 금지:** `params`(작업에 기록됨)나 Type Pack 속성(`secret`/`credential` 타입 거부)에 자격 증명을 넣지 마세요.

## 참고 {#next-see-also}

- [스코프 레퍼런스](../reference/scopes.md) · [SDK, `ctx` 및 생명주기](sdk.md) · [배포, 게시 및 업데이트](publishing.md)
