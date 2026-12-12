# SDK, `ctx` 및 생명주기

SDK는 현재 앱 릴리스와 일치하는 단일 TypeScript 파일([`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" })입니다. 저장소에 복사해 `./sdk`에서 import하세요.

## 정의 헬퍼 {#the-two-define-helpers}

두 헬퍼 모두 타입 검사용 항등 함수입니다.

| 헬퍼 | 검증 대상 |
|---|---|
| `definePlugin({ manifest, run })` | 단일 플러그인(`run(ctx: HostContext): Promise<RunResult \| void>`) |
| `definePluginPack({ identifier, name, version, summary?, description?, plugins })` | 다중 플러그인 번들([플러그인 매니페스트 및 팩](plugin-manifest.md#plugin-packs) 참고) |

모든 그래프 변경은 `ctx`를 통해 수행하며, 반환값 `RunResult`(`{ summary?, counts? }`)는 Tasks 패널 표시용입니다.

## `HostContext` (`ctx`) {#hostcontext-ctx}

`ctx`는 메인 스레드 호스트로 연결되는 Comlink 프록시입니다. 스코프가 필요한 멤버(`graph`, `net`, `service`, `config`)는 해당 [스코프](../reference/scopes.md)가 승인되지 않으면 `undefined`이므로 옵셔널 체이닝으로 방어하세요.

### 항상 제공되는 멤버 {#always-present}

| 멤버 | 타입 | 설명 |
|---|---|---|
| `ctx.run` | `{ runId, projectId, pluginId, grantedScopes, platform }` | 실행 식별 정보(`platform`은 `"web"` 또는 `"desktop"`). |
| `ctx.input` | `{ selection: string[] }` | 대상 노드 ID 목록 — 전체 목록으로 `run`이 **한 번** 호출됩니다. AI 에이전트가 호출할 때는 `consumes`로 필터링되지 않으므로 노드 타입을 직접 확인하세요(전체 그래프 플러그인은 `selection` 무시). |
| `ctx.params` | `Readonly<Record<string, unknown>>` | 실행 전 폼 입력(`format: "file"`은 `File`/`File[]`). 폼은 `default`/`pattern`/`min`/`max`를 적용하지 않고 AI 에이전트는 `required`도 건너뛰므로 `run`에서 직접 검증·기본값 처리하세요. |
| `ctx.progress` | `{ set?, log?, status? }` | Tasks 패널에는 `set({ percent?, message? })`만 표시됩니다(`phase`, `log`, `status`는 현재 무시됨). |
| `ctx.signal`, `ctx.onCancel` | `AbortSignal`, `(fn) => void` | 협력적 취소 — 작업 단위마다 `ctx.signal.aborted`를 확인하세요. |
| `ctx.retain`, `ctx.retainExcerpt` | 선택 메서드 | 원본 HTTP 2xx API 응답을 노드에 첨부([원본 API 결과 보존](#retain) 참고). |

### 스코프 기반 멤버 {#scope-gated-members}

#### `graph` (`scopes.graph`) {#graph}

각 메서드는 해당 동사 스코프가 승인된 경우에만 존재합니다([스코프 레퍼런스](../reference/scopes.md#graph)).

```ts
// 읽기: node:read / edge:read
ctx.graph?.get?(nodeId): Promise<GraphNode | null>
ctx.graph?.list?(opts?: { type?: string }): Promise<{ nodes: GraphNode[] }>
ctx.graph?.edges?(): Promise<GraphEdge[]>
ctx.graph?.neighbors?(nodeId): Promise<{ nodes: GraphNode[]; edges: GraphEdge[] }>

// 쓰기: node:create|update|delete / edge:create|delete (모두 검토 대기열에 스테이징)
ctx.graph?.createNode?(draft: EntityDraft): Promise<GraphNode>
ctx.graph?.updateNode?(nodeId, data): Promise<void>
ctx.graph?.deleteNode?(nodeId): Promise<void>
ctx.graph?.createEdge?(edge: EdgeDraft): Promise<void>
ctx.graph?.updateEdge?(edgeId, patch: { label?: string; data?: Record<string, unknown> }): Promise<void> // edge:create
ctx.graph?.deleteEdge?(edgeId): Promise<void>
ctx.graph?.deleteNodes?(ids: string[]): Promise<{ deleted: number }>
ctx.graph?.deleteEdges?(ids: string[]): Promise<{ deleted: number }>
```

핵심 동작:

- **복사본과 숨김 필드:** 읽기는 공개 `data`의 복사본을 반환합니다(`_` 접두사 키 제외; 이 플러그인이 노드에 원본 결과를 보존해 둔 경우 `node.hidden`에 본인 슬롯 요약 포함). 변경은 `updateNode`/`updateEdge`만 사용하세요.
- **중복 제거 및 검증:** `createNode`는 정규화 `type` + `identity_properties`(또는 `label_property`)로 중복을 판별해 기존 노드에 병합합니다. `createNode`/`updateNode`는 설치된 [Type Pack 검사](typepacks.md#what-the-app-checks-on-node-data)와 200단계 중첩 제한을 적용하며, 서버 적용 시 정수는 64비트 범위 내여야 합니다(큰 ID는 문자열로 저장).
- **`updateNode` 병합 규칙:** 전달된 키만 교체하고 나머지는 유지하며 `""`/`null`은 무시합니다(필드 지우기 불가). 특수 병합 필드:
  - `tlp`는 **절대 낮아지지 않습니다**(`CLEAR`/`WHITE` < `GREEN` < `AMBER` < `AMBER+STRICT` < `RED`, 동급이면 기존 주석 유지).
  - 목록 필드(`source_report`, `created_by`, `markings` `; `, `tags` `, `, `references` 줄바꿈)는 기존 문자열/배열 형태를 유지하며 중복 없이 이어 붙입니다.
- **엣지:** 방향이 있는 `(from, to)` 쌍당 엣지 1개 — 이미 연결된 쌍에 `createEdge`를 호출하면 라벨 변경을 제안합니다(다른 writer가 같은 라벨을 확인하면 `corroborated_by`에 기록). `data`는 **Recorded with this link**에 읽기 전용으로 표시되며 호스트 예약 키(`confidence`, `confidence_source`, `label_source`, `corroborated_by`)는 거부됩니다. `updateEdge`는 전달된 최상위 `data` 키를 통째로 교체하며 변경 없는 호출은 스테이징하지 않습니다.
- **대량 삭제:** `deleteNodes`/`deleteEdges`는 단일 브리지 호출입니다(반복문 대신 사용). 알 수 없는 ID가 하나라도 있으면 전체 호출이 실패합니다.

<div id="net-network"></div>

#### `net` (`network` / `network_configurable` 스코프) {#net-network-scope}

```ts
ctx.net?.fetch?(input: string, init?: SafeRequestInit): Promise<SafeResponse>
```

- 선언된 `scopes.network` 엔드포인트와 분석가가 설정한 `network_configurable` URL로 제한됩니다([이그레스 허용 목록](security.md#egress)).
- **자격 증명 및 리다이렉트:** 요청 헤더(`Authorization` 포함)는 그대로 전달되며 쿠키는 전송되지 않고 `referrerPolicy`는 `"no-referrer"`입니다. 사용자 정의 헤더나 본문이 있는 요청은 **3xx 리다이렉트를 따라가지 않고**(`redirect not followed…` 오류) 거부해 자격 증명 유출을 막습니다. 쿼리 문자열에 API 키를 넣지 마세요.
- **타임아웃:** 본문 포함 기본 60초(`init.timeoutMs` 1초~10분). 초과 시 `TimeoutError`(메서드와 출처만 포함), 실행 중지 시 `AbortError`로 거부됩니다. `TimeoutError`를 catch해도 호스트가 무응답 출처를 기억해 분석가/에이전트에 알립니다. HTTP `429` 백오프는 직접 구현하고 대기 중 `ctx.progress.set({ message })`로 알리세요.

#### `net.probe` (`web_probe` 스코프, 데스크탑 전용) {#netprobe-web_probe-scope}

```ts
ctx.net?.probe?(input: string, init?: SafeProbeInit): Promise<SafeProbeResponse>
```

웹에서는 `undefined`입니다(기능 감지 후 폴백 구현). 임의의 공개 호스트(80/443 포트)에 익명 GET/HEAD/POST 단일 요청을 보내며 `cookie`/`authorization`/`host`/포워딩 헤더 제거, 루프백·사설망 차단, 리다이렉트 미추적(`redirectUrl` 반환)을 강제합니다. 실패 시 throw 대신 `{ status: 0, error }`를 반환합니다. 제한: `maxBytes` 기본 512 KiB(최대 2 MiB), `timeoutMs` 기본 8초(1~20초), 동시 48 / 대기 2,048개.

- `bodyEncoding: "base64"`: 파비콘 등 바이너리 본문을 base64로 반환.
- `headerNames: true`(GET/HEAD): HTTP/1.1로 본문을 읽지 않고 서버 원본 헤더 이름 목록을 순서대로 반환.

#### `service` (`scopes.services`) {#service}

```ts
ctx.service?(name: string, path: string, init?: SafeRequestInit): Promise<SafeResponse>
```

VINEYARD 운영 서비스(`rdap`, 허용된 팩 전용 `telegram`)를 이름으로 호출합니다. 로컬 모드에서는 예외가 발생합니다(VINEYARD 계정 필요). 호스트가 기본 URL을 해석해 분석가 인증을 붙이며(직접 넘긴 `Authorization` 무시), 서비스 루트를 벗어나는 경로(`..`, 절대 URL)와 3xx 리다이렉트를 거부합니다. `init.timeoutMs`는 `net.fetch`와 동일합니다.

#### `config` (`scopes.config`) {#config}

```ts
ctx.config?: Readonly<Record<string, string | number | boolean>>
```

분석가가 설정한 선언 키의 읽기 전용 맵입니다(설정된 키가 없으면 `undefined`이므로 `ctx.config?.key ?? default` 사용). [비밀값 처리](security.md#secret-handling) 참고.

### 원본 API 결과 보존 {#retain}

최근 HTTP 2xx 텍스트/JSON 응답을 노드의 숨김 `__plugin_results` 슬롯에 첨부합니다([Properties → Plugin raw results](../guide/properties.md#plugin-raw-results)에서 조회).

```ts
ctx.retain?(nodeId, op, response, opts?): Promise<RetainResult>
ctx.retainExcerpt?(nodeId, op, response, pointers: string | string[], opts?): Promise<RetainResult>
```

- **기능 감지 필수:** 구버전 앱이거나 분석가가 **Keep raw results**를 `Off`로 두면 `undefined`입니다.
- **키 및 발췌:** `(plugin, op)`당 최신 1건만 유지(`op`는 `/^[a-z][a-z0-9_]{0,63}$/`). 응답 하나가 여러 노드를 담으면 `retainExcerpt`에 JSON Pointer(`"/matches/3"`)를 넘겨 필요한 부분만 발췌하세요.
- **프라이버시 및 제한:** 호스트는 타임스탬프·플러그인 버전·팩 ref·HTTP 상태·`content_type`·`params`·발췌 포인터만 기록하며 요청 URL·헤더는 저장하지 않습니다. 설정 비밀값이나 세션 토큰이 포함된 응답은 거부됩니다. 한도: 항목당 512 KiB, 노드당 2 MiB, 실행당 32 MiB. 거부 시 예외 없이 `{ kept: false, reason }`을 반환합니다.
- **스테이징:** 실행이 적용될 때 후속 배치 쓰기로 저장됩니다(그래프 변경 없이 원본 결과만 있으면 즉시 저장).

## 작업 생명주기 및 제한 {#lifecycle}

각 플러그인 실행은 전용 Web Worker에서 `running` 상태로 시작해 `succeeded`, `failed`, `cancelled` 중 하나로 종료됩니다.

- **협력적 취소 (3초 유예):** Stop 시 `ctx.signal`이 중단되고 워커 종료 전 **3초**의 정리 유예가 주어집니다. Stop(또는 예기치 않은 리로드/크래시) 직전까지 스테이징된 변경 사항은 검토 가능 상태로 유지됩니다.
- **실행 시간 예산 (`lifecycle.timeout_ms`):** 기본 **10분**, 최대 **60분**(`lifecycle: { timeout_ms: 30000 }`으로 조정). 초과 시 워커가 강제 종료되고 실행이 실패합니다. **실패한 실행은 스테이징된 변경 사항을 모두 폐기합니다.**
- **시작 실패:** 워커와 모듈 로드는 **60초** 내에 완료되어야 하며, 샌드박스 시작 실패·응답 파싱 실패·스토리지 차단 불가 환경에서도 `failed`로 종료됩니다.

<div id="createmockcontext"></div>

## `createMockContext`로 테스트하기 {#testing-with-createmockcontext}

`createMockContext(opts)`는 인메모리 `HostContext`와 검증용 `ctx.mock`(`nodes`, `edges`, `createdNodes`, `createdEdges`, `deletedNodeIds`, `deletedEdgeIds`, `updatedNodes`, `progress`, `retained`)을 생성합니다. 옵션: `nodes`, `edges`, `params`, `config`, `selection`, `grantedScopes`, `projectId`, `pluginId`, `signal`, `netHandler`, `probeHandler`, `retain`.

프로덕션 앱과의 주요 차이점:

| 영역 | `createMockContext` | 프로덕션 앱 |
|---|---|---|
| 읽기 스코프 및 가시성 | 그래프 동사가 하나라도 있으면 읽기 허용; 쓰기가 즉시 읽기에 반영; 원본 객체 반환 | `node:read`/`edge:read` 필요; 라이브 그래프 기준(신규 노드 `get` 외 스테이징 미노출); 복사본 반환 |
| `list({ type })` 및 중복 제거 | `type` 필터 무시; 식별자 중복 제거·Type Pack 검증 없음 | `type` 필터 적용; 생성 시 중복 제거; Type Pack 검증 수행 |
| `updateNode` / `createEdge` | `""`/`null` 덮어쓰기; `tlp`/목록 교체; `createEdge` 중복 추가·`data` 미저장; `updateEdge` 없음 | `""`/`null` 무시; `tlp`/목록 병합 규칙 적용; 기존 쌍 라벨 변경; `updateEdge` 지원 |
| 알 수 없는 ID | 조용히 무시 | 예외 발생 |
| 네트워크 및 서비스 | `netHandler`가 허용 목록·타임아웃·리다이렉트 규칙 생략; `ctx.service` 없음 | 허용 목록·타임아웃·리다이렉트 차단·`ctx.service` 강제 |
| `signal`, `config`, `platform` | `signal` 미전달 시 `undefined`(`onCancel` 미호출); `config` 기본 `{}`; `platform`은 `"web"` | `signal` 항상 존재; `config` 미설정 시 `undefined`; `"web"` 또는 `"desktop"` |

## 참고 {#next-see-also}

- [퀵스타트](quickstart.md) · [플러그인 매니페스트 및 팩](plugin-manifest.md)
- [스코프 레퍼런스](../reference/scopes.md) · [샌드박스 및 보안](security.md)
