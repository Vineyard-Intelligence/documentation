# 스코프 레퍼런스

플러그인이 `manifest.scopes`에 선언할 수 있는 모든 권한 키, 스키마 필드, 그리고 해제되는 `ctx` 멤버 카탈로그입니다. 선언하지 않은 스코프의 `ctx` 멤버는 `undefined`입니다. 런타임 강제(샌드박스, 이그레스 허용 목록, CORS, 비밀값)는 [샌드박스 및 보안](../develop/security.md)을, 메서드 시그니처는 [SDK, `ctx` 및 생명주기](../develop/sdk.md)를 참고하세요.

`scopes`는 여섯 개의 선택적 키를 받습니다:

```jsonc
"scopes": {
  "graph": ["node:read", "edge:create"],
  "network": [{ "endpoint": "https://api.example.com/v1", "methods": ["POST"] }],
  "network_configurable": [{ "config_key": "misp_url", "methods": ["POST"] }],
  "web_probe": { "purpose": "check whether a profile page exists" },
  "services": ["rdap"],
  "config": [{ "key": "api_key", "type": "string", "secret": true }]
}
```

## `graph` {#graph}

하나 이상의 동사를 선언하면 `ctx.graph`가 제공되며, 각 메서드는 해당 동사가 필요합니다. 모든 그래프 쓰기는 검토 대기열에 스테이징되며 프로젝트를 직접 변경하지 않습니다.

| 동사 | 권한 | `ctx` 멤버 |
|---|---|---|
| `node:read` | 노드 조회 / 목록 | `ctx.graph.get`, `ctx.graph.list` |
| `node:create` | 노드 생성 | `ctx.graph.createNode` |
| `node:update` | 노드 `data` 수정 | `ctx.graph.updateNode` |
| `node:delete` | 단일/대량 노드 삭제(단일 작업) | `ctx.graph.deleteNode`, `ctx.graph.deleteNodes` |
| `edge:read` | 엣지 / 1-hop 이웃 조회 | `ctx.graph.edges`, `ctx.graph.neighbors` |
| `edge:create` | 엣지 생성 및 수정 | `ctx.graph.createEdge`, `ctx.graph.updateEdge` |
| `edge:update` | 스키마상 허용 | *(메서드 없음 — `updateEdge`는 `edge:create`로 부여)* |
| `edge:delete` | 단일/대량 엣지 삭제(단일 작업) | `ctx.graph.deleteEdge`, `ctx.graph.deleteEdges` |

## `network` {#network}

`ctx.net.fetch`를 여는 `NetworkScope` 객체 배열입니다.

| 필드 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `endpoint` | string (`uri`) | 예 | 정확한 출처 및 선택적 경로 세그먼트 접두사(와일드카드 불가; `/v1`은 `/v1/search`와 일치하지만 `/v1beta`와는 불일치). |
| `methods` | `("GET"\|"POST"\|"PUT"\|"PATCH"\|"DELETE")[]` | 예 | 허용 HTTP 메서드(빈 배열 = 모든 메서드 허용). |
| `purpose` | string | 아니오 | 설치 승인 대화 상자에 표시되는 사유. |

플러그인은 직접 네트워크에 접근할 수 없으며 모든 외부 요청은 `ctx.net.fetch`를 거칩니다. 쿠키는 전송되지 않으며 VINEYARD 백엔드 출처로의 요청은 거부됩니다. [SDK — `net`](../develop/sdk.md#net-network-scope) 및 [샌드박스 및 보안](../develop/security.md#egress)을 참고하세요.

## `network_configurable` {#network_configurable}

자체 호스팅 MISP·OpenCTI처럼 분석가만 주소를 아는 서버용입니다. 분석가가 설정한 URL을 `ctx.net.fetch` 엔드포인트에 추가하는 `ConfigurableNetworkScope` 배열입니다.

| 필드 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `config_key` | string (`^[a-z0-9_]+$`) | 예 | **같은** 플러그인의 `type: "url"`인 `scopes.config` 키와 일치해야 합니다. |
| `methods` | `HttpMethod[]` | 예 | 허용 대문자 HTTP 메서드(빈 배열 = 모두 허용). |
| `purpose` | string | 아니오 | 설치 승인 대화 상자에 표시되는 사유. |
| `schemes` | `("https" \| "http")[]` | 아니오 | 허용 스킴(기본 `["https"]`). TLS를 쓸 수 없는 서버에만 `http`를 추가하세요. 웹 앱에서는 `localhost`에서만 `http`가 허용됩니다. |

분석가가 입력한 URL에는 자격 증명·쿼리·프래그먼트가 없어야 하며 VINEYARD 백엔드 주소는 사용할 수 없습니다. 주소가 설정되기 전에는 권한이 부여되지 않습니다. 데스크탑 앱에서 루프백·사설망 서버는 데스크탑 설정의 **Additional trusted origins**에 명시적으로 신뢰를 추가해야 합니다.

## `web_probe` {#web_probe}

단일 객체(`{ purpose?: string }`), **데스크탑 전용**(웹에서는 `ctx.net.probe`가 `undefined`). 임의의 공개 호스트에 대한 익명 단일 프로브 요청을 허용합니다. 쿠키·자격 증명이 제거되고, 리다이렉트를 따라가지 않으며(`redirectUrl` 반환), 사설망·루프백 대상이 차단되고 크기/타임아웃이 상한으로 제한됩니다. [SDK — `net.probe`](../develop/sdk.md#netprobe-web_probe-scope) 참고.

## `services` {#services}

`ctx.service(name, path, init)`로 이름을 지정해 호출하는 VINEYARD 운영 서비스 배열입니다(로그인된 VINEYARD 계정 필요, 로컬 모드에서는 차단). 카탈로그에서는 `scopes_summary.network` 대신 별도의 `services` 필드로 표시됩니다.

| 서비스 | 용도 |
|---|---|
| `rdap` | 모든 RIR에 걸쳐 정규화된 캐시 기반 IP RDAP 조회 |
| `telegram` | 읽기 전용 Telegram 정찰(지정된 팩에 한해 허용) |

## `config` {#config}

`ctx.config` 읽기 전용 맵으로 노출되는 `ConfigValue` 배열입니다(값이 하나도 없으면 `undefined`이므로 `ctx.config?.key ?? default`로 읽으세요).

| 필드 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `key` | string (`^[a-z0-9_]+$`) | 예 | 안정적인 설정 키. |
| `type` | `"string" \| "number" \| "boolean" \| "url" \| "enum"` | 예 | 변환될 값 타입. |
| `label` | string | 아니오 | Run plugins 설정 및 **Settings → Keys & Secrets** 표시 라벨. |
| `enum` | `string[]` | 아니오 | `type: "enum"`일 때 선택지. |
| `secret` | boolean | 아니오 | 입력 필드를 마스킹하고 작업/대화 기록에 남기지 않습니다. **플러그인의 `ctx.config`로는 그대로 전달됩니다.** |
| `optional` | boolean | 아니오 | 안내용(`false`면 UI에 필수 표시되지만 비어 있어도 실행이 차단되지는 않음). |
| `scope` | `"plugin" \| "project" \| "user"` | 아니오 | 허용되지만 읽지 않습니다. |

**같은 Plugin Pack** 안에서 선언한 네트워크 출처 집합(`network_configurable` 키 포함)이 동일한 멤버들은 같은 키 값을 공유하므로 분석가가 한 번만 입력하면 됩니다. 각 플러그인은 여전히 본인 매니페스트에 선언한 키만 받습니다. 저장·암호화 규칙은 [샌드박스 및 보안](../develop/security.md#secret-handling)을 참고하세요.

## 항상 사용 가능한 `ctx` 멤버 {#not-scopes}

`ctx.params`, `ctx.progress`, `ctx.signal`, `ctx.onCancel`, `ctx.run`, `ctx.input`, `ctx.retain`, `ctx.retainExcerpt`는 스코프 선언 없이 항상 제공됩니다. [SDK — 항상 제공되는 멤버](../develop/sdk.md#always-present)를 참고하세요.

## 참고 {#next-see-also}

- [플러그인 매니페스트 스키마](plugin-schema.md) · [SDK, `ctx` 및 생명주기](../develop/sdk.md) · [샌드박스 및 보안](../develop/security.md)
