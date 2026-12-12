# SDK, `ctx` & lifecycle

The SDK is a single TypeScript file ([`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" }) matching the current app release. Copy it into your repo and import from `./sdk`.

## Define helpers

Both helpers are type-checking identity functions:

| Helper | Validates |
|---|---|
| `definePlugin({ manifest, run })` | Single plugin (`run(ctx: HostContext): Promise<RunResult \| void>`) |
| `definePluginPack({ identifier, name, version, summary?, description?, plugins })` | Multi-plugin bundle (see [Plugin Packs](plugin-manifest.md#plugin-packs)) |

`run` performs all graph effects through `ctx`; the returned `RunResult` (`{ summary?, counts? }`) is display-only in the Tasks panel.

## `HostContext` (`ctx`)

`ctx` is a Comlink proxy to the main-thread host. Scope-gated members (`graph`, `net`, `service`, `config`) are `undefined` unless their [scope](../reference/scopes.md) was granted — guard with optional chaining.

### Always present {#always-present}

| Member | Type | Notes |
|---|---|---|
| `ctx.run` | `{ runId, projectId, pluginId, grantedScopes, platform }` | Run identity (`platform` is `"web"` or `"desktop"`). |
| `ctx.input` | `{ selection: string[] }` | Target node IDs — `run` is called **once** with the full list. When invoked by the AI agent, IDs are not filtered to `consumes`, so validate node types (and ignore `selection` in whole-graph plugins). |
| `ctx.params` | `Readonly<Record<string, unknown>>` | Pre-run form values (`File`/`File[]` for `format: "file"`). Always validate and default in `run` (form skips `default`/`pattern`/`min`/`max`; AI agent skips `required` too). |
| `ctx.progress` | `{ set?, log?, status? }` | Only `set({ percent?, message? })` is surfaced in Tasks (`phase`, `log`, and `status` are currently ignored). |
| `ctx.signal`, `ctx.onCancel` | `AbortSignal`, `(fn) => void` | Cooperative cancellation — observe `ctx.signal.aborted` between units of work. |
| `ctx.retain`, `ctx.retainExcerpt` | Optional methods | Attach raw HTTP 2xx API responses to nodes (see [Retaining raw API results](#retain)). |

### Scope-gated members

#### `graph` (`scopes.graph`) {#graph}

Each method exists only if its corresponding verb is granted ([Scopes reference](../reference/scopes.md#graph)):

```ts
// Reads: node:read / edge:read
ctx.graph?.get?(nodeId): Promise<GraphNode | null>
ctx.graph?.list?(opts?: { type?: string }): Promise<{ nodes: GraphNode[] }>
ctx.graph?.edges?(): Promise<GraphEdge[]>
ctx.graph?.neighbors?(nodeId): Promise<{ nodes: GraphNode[]; edges: GraphEdge[] }>

// Writes: node:create|update|delete / edge:create|delete (all staged for review)
ctx.graph?.createNode?(draft: EntityDraft): Promise<GraphNode>
ctx.graph?.updateNode?(nodeId, data): Promise<void>
ctx.graph?.deleteNode?(nodeId): Promise<void>
ctx.graph?.createEdge?(edge: EdgeDraft): Promise<void>
ctx.graph?.updateEdge?(edgeId, patch: { label?: string; data?: Record<string, unknown> }): Promise<void> // edge:create
ctx.graph?.deleteEdge?(edgeId): Promise<void>
ctx.graph?.deleteNodes?(ids: string[]): Promise<{ deleted: number }>
ctx.graph?.deleteEdges?(ids: string[]): Promise<{ deleted: number }>
```

Key behaviors:

- **Copies & hidden fields:** Reads return copies of visible `data` (`_`-prefixed keys are stripped; if this plugin previously retained raw results on a node, `node.hidden` summarizes its own slot). Mutate only via `updateNode` / `updateEdge`.
- **De-duplication & validation:** `createNode` de-duplicates by canonical `type` + `identity_properties` (or `label_property`), merging into an existing node if matched. Both `createNode` and `updateNode` enforce installed [Type Pack checks](typepacks.md#what-the-app-checks-on-node-data) and reject data nested deeper than 200 levels; integers applied on the server must stay within signed/unsigned 64-bit bounds (store large IDs as strings).
- **`updateNode` merge rules:** Replaces provided keys, keeps others, and ignores `""`/`null` (cannot clear fields). Special merge fields:
  - `tlp` is **never lowered** (`CLEAR`/`WHITE` < `GREEN` < `AMBER` < `AMBER+STRICT` < `RED`, preserving extra annotations on equal rank).
  - List fields (`source_report`, `created_by`, `markings` `; `, `tags` `, `, `references` newline) append deduplicated items while keeping the existing string/array shape.
- **Edges:** One edge per ordered `(from, to)` pair — `createEdge` on an existing pair proposes a relabel (or records `corroborated_by` when another writer confirms the same label). `data` is shown read-only under **Recorded with this link** (host keys `confidence`, `confidence_source`, `label_source`, `corroborated_by` are rejected). `updateEdge` replaces each top-level `data` key whole. No-op edge calls stage nothing.
- **Bulk deletes:** `deleteNodes` / `deleteEdges` are single bridge calls (prefer over loops); any unknown ID fails the whole call.

<div id="net-network"></div>

#### `net` (`network` / `network_configurable` scopes) {#net-network-scope}

```ts
ctx.net?.fetch?(input: string, init?: SafeRequestInit): Promise<SafeResponse>
```

- Restricted to declared `scopes.network` endpoints and analyst-configured `network_configurable` URLs (see [Egress allowlist](security.md#egress)).
- **Credentials & redirects:** Request headers (including `Authorization`) pass through unchanged; cookies are never sent and `referrerPolicy` is `"no-referrer"`. Any request with custom headers or a body **never follows 3xx redirects** (rejects with `redirect not followed…`) so credentials cannot leak across origins. Avoid API keys in query strings.
- **Deadlines & timeouts:** Default 60 s covering the full body (`init.timeoutMs` clamped to 1 s – 10 min). Missed deadlines reject with `TimeoutError` (method + origin only); stopped runs reject with `AbortError`. The host tracks timed-out origins and notifies the analyst/agent even if you catch `TimeoutError`. Handle HTTP `429` backoff yourself and report waits via `ctx.progress.set({ message })`.

#### `net.probe` (`web_probe` scope, desktop only) {#netprobe-web_probe-scope}

```ts
ctx.net?.probe?(input: string, init?: SafeProbeInit): Promise<SafeProbeResponse>
```

Absent on web (feature-detect and fall back). Sends one anonymous GET/HEAD/POST to an arbitrary public host on port 80/443 — strips `cookie`/`authorization`/`host`/forwarding headers, refuses loopback/private targets, never follows redirects (returns `redirectUrl`), and resolves `{ status: 0, error }` on failure instead of throwing. Limits: `maxBytes` default 512 KiB (max 2 MiB), `timeoutMs` default 8 s (1–20 s), 48 concurrent / 2,048 queued.

- `bodyEncoding: "base64"` returns binary payloads (e.g. favicons) base64-encoded.
- `headerNames: true` (GET/HEAD) uses HTTP/1.1 and returns raw server header names in order without reading the body.

#### `service` (`scopes.services`) {#service}

```ts
ctx.service?(name: string, path: string, init?: SafeRequestInit): Promise<SafeResponse>
```

Calls Vineyard-operated services by name (`rdap`, or `telegram` for authorized packs). Throws in local mode (requires a Vineyard account). The host resolves the base URL and attaches the analyst's auth (`Authorization` headers you pass are ignored), rejects paths escaping the service root (`..` or absolute URLs), and never follows 3xx redirects. `init.timeoutMs` works as in `net.fetch`.

#### `config` (`scopes.config`) {#config}

```ts
ctx.config?: Readonly<Record<string, string | number | boolean>>
```

Read-only map of declared keys set by the analyst (`undefined` until at least one key is set — use `ctx.config?.key ?? default`). See [Secret handling](security.md#secret-handling).

### Retaining raw API results {#retain}

Attach the latest HTTP 2xx text/JSON response to a node's hidden `__plugin_results` slot (viewed under [Properties → Plugin raw results](../guide/properties.md#plugin-raw-results)):

```ts
ctx.retain?(nodeId, op, response, opts?): Promise<RetainResult>
ctx.retainExcerpt?(nodeId, op, response, pointers: string | string[], opts?): Promise<RetainResult>
```

- **Feature-detect first:** Both methods are `undefined` on older builds or when the analyst sets **Keep raw results** to `Off`.
- **Keying & excerpts:** One latest entry per `(plugin, op)` (`op` matches `/^[a-z][a-z0-9_]{0,63}$/`). Use `retainExcerpt` with JSON Pointers (`"/matches/3"`) when one response covers multiple nodes.
- **Privacy & limits:** Host records timestamp, plugin version, pack ref, HTTP status, `content_type`, `params`, and excerpt pointers — never request URLs or headers. Responses containing config secrets or session tokens are refused. Caps: 512 KiB/entry, 2 MiB/node, 32 MiB/run. Refusals resolve `{ kept: false, reason }` without throwing.
- **Staging:** Flushed in follow-up batch writes when the run is applied (or directly if the run staged only raw results).

## Task lifecycle & limits {#lifecycle}

Each plugin run spawns one dedicated Web Worker in `running` and ends in `succeeded`, `failed`, or `cancelled`.

- **Cooperative cancel (3 s grace):** Stopping a task aborts `ctx.signal` and waits **3 seconds** for `run` to unwind before terminating the worker. Changes already staged before Stop (or before an unexpected reload/crash) stay available for review.
- **Wall-clock budget (`lifecycle.timeout_ms`):** Default **10 minutes**, capped at **60 minutes** (declare `lifecycle: { timeout_ms: 30000 }` to adjust). Past the budget, the worker is terminated and the run fails. **Any failed run discards its staged changes.**
- **Startup failures:** Loading the worker + module times out after **60 seconds**; sandbox startup, unreadable replies, or blocked-storage failure also end the run as `failed`.

<div id="createmockcontext"></div>

## Testing with `createMockContext` {#testing-with-createmockcontext}

`createMockContext(opts)` builds an in-memory `HostContext` plus a `ctx.mock` assertion record (`nodes`, `edges`, `createdNodes`, `createdEdges`, `deletedNodeIds`, `deletedEdgeIds`, `updatedNodes`, `progress`, `retained`). Options: `nodes`, `edges`, `params`, `config`, `selection`, `grantedScopes`, `projectId`, `pluginId`, `signal`, `netHandler`, `probeHandler`, `retain`.

Key differences from production to keep in mind:

| Area | `createMockContext` | Production app |
|---|---|---|
| Read scopes & visibility | Reads always exist if any graph verb is granted; writes appear in reads immediately; returns raw objects | Requires `node:read` / `edge:read`; reads come from live graph (staged writes hidden except `get` on newly created nodes); returns copies |
| `list({ type })` & de-dup | Ignores `type` filter; no identity de-dup; no Type Pack validation | Filters by `type`; deduplicates on create; validates against Type Packs |
| `updateNode` / `createEdge` | Overwrites with `""`/`null`; replaces `tlp`/lists; `createEdge` adds duplicates without edge `data`; no `updateEdge` | Ignores `""`/`null`; enforces `tlp`/list merge rules; relabels existing pairs; supports `updateEdge` |
| Unknown IDs | Silently ignored | Throws on unknown node/edge IDs |
| Network & services | `netHandler` skips allowlist, deadlines, and redirect rules; no `ctx.service` | Enforces allowlist, timeouts, redirect blocking, and `ctx.service` |
| `signal`, `config`, `platform` | `signal` undefined unless passed (`onCancel` unused); `config` defaults to `{}`; `platform` is `"web"` | `signal` always present; `config` undefined until set; `"web"` or `"desktop"` |

## See also

- [Quickstart](quickstart.md) · [Plugin manifests & packs](plugin-manifest.md)
- [Scopes reference](../reference/scopes.md) · [Sandbox & security](security.md)
