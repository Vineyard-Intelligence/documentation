# Scopes reference

Catalog of every permission key a plugin can declare in `manifest.scopes`, its schema fields, and the `ctx` members it unlocks. Undeclared scopes leave the corresponding `ctx` members `undefined`. For runtime enforcement (sandbox, egress allowlist, CORS, secrets), see [Sandbox & security](../develop/security.md); for method signatures, see [SDK, `ctx` & lifecycle](../develop/sdk.md).

`scopes` accepts six optional keys:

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

`ctx.graph` is present when at least one verb is declared; each method requires its specific verb. Graph writes are staged for analyst review and never mutate the project directly.

| Verb | Grants | `ctx` member(s) |
|---|---|---|
| `node:read` | Read / list nodes | `ctx.graph.get`, `ctx.graph.list` |
| `node:create` | Create nodes | `ctx.graph.createNode` |
| `node:update` | Patch node `data` | `ctx.graph.updateNode` |
| `node:delete` | Delete one or many nodes (single bounded op) | `ctx.graph.deleteNode`, `ctx.graph.deleteNodes` |
| `edge:read` | Read edges / 1-hop neighborhood | `ctx.graph.edges`, `ctx.graph.neighbors` |
| `edge:create` | Create or amend edges | `ctx.graph.createEdge`, `ctx.graph.updateEdge` |
| `edge:update` | Accepted by schema | *(no method — `updateEdge` uses `edge:create`)* |
| `edge:delete` | Delete one or many edges (single bounded op) | `ctx.graph.deleteEdge`, `ctx.graph.deleteEdges` |

## `network` {#network}

Array of `NetworkScope` objects unlocking `ctx.net.fetch`.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `endpoint` | string (`uri`) | yes | Exact origin and optional path-segment prefix (no wildcards; `/v1` matches `/v1/search`, not `/v1beta`). |
| `methods` | `("GET"\|"POST"\|"PUT"\|"PATCH"\|"DELETE")[]` | yes | Allowed HTTP verbs (empty array = all verbs). |
| `purpose` | string | no | Shown on the install approval dialog. |

Plugins have no direct network access; all external requests go through `ctx.net.fetch`, never send cookies, and are refused for the Vineyard backend's own origin. See [SDK — `net`](../develop/sdk.md#net-network-scope) and [Sandbox & security](../develop/security.md#egress).

## `network_configurable` {#network_configurable}

For self-hosted servers whose URL only the analyst knows (e.g. MISP, OpenCTI). Array of `ConfigurableNetworkScope` objects adding the analyst's configured URL to `ctx.net.fetch`.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `config_key` | string (`^[a-z0-9_]+$`) | yes | Must match a `scopes.config` entry with `type: "url"` in the **same** plugin. |
| `methods` | `HttpMethod[]` | yes | Allowed upper-case HTTP verbs (empty array = all verbs). |
| `purpose` | string | no | Shown on the install approval dialog. |
| `schemes` | `("https" \| "http")[]` | no | Allowed URL schemes (default `["https"]`). List `http` only if the server cannot serve TLS; the web app allows `http` only on `localhost`. |

The analyst's URL must have no credentials, query, or fragment and cannot point at the Vineyard backend. Until configured, the entry grants nothing. On desktop, servers on loopback or private networks require explicit trust via **Additional trusted origins** in Desktop Settings.

## `web_probe` {#web_probe}

Single object (`{ purpose?: string }`), **desktop only** (`ctx.net.probe` is `undefined` on web). Grants anonymous single-request probes against arbitrary public hosts — no cookies/credentials, no redirects followed (returns `redirectUrl`), private/loopback targets blocked, and bounded size/timeout. See [SDK — `net.probe`](../develop/sdk.md#netprobe-web_probe-scope).

## `services` {#services}

Array of Vineyard-operated service names called via `ctx.service(name, path, init)` (requires a signed-in Vineyard account; blocked in local mode). Shown in its own `services` catalog field rather than `scopes_summary.network`.

| Service | Purpose |
|---|---|
| `rdap` | Cached IP RDAP lookups normalized across RIRs |
| `telegram` | Read-only Telegram reconnaissance (restricted to named packs) |

## `config` {#config}

Array of `ConfigValue` objects exposed as a read-only map at `ctx.config` (undefined until at least one key has a value — read with `ctx.config?.key ?? default`).

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `key` | string (`^[a-z0-9_]+$`) | yes | Stable config key. |
| `type` | `"string" \| "number" \| "boolean" \| "url" \| "enum"` | yes | Coerced value type. |
| `label` | string | no | Label in Run plugins Settings and **Settings → Keys & Secrets**. |
| `enum` | `string[]` | no | Choices when `type: "enum"`. |
| `secret` | boolean | no | Masks the input field and keeps the value out of task/chat records. **Still delivered to the plugin** in `ctx.config`. |
| `optional` | boolean | no | Advisory only (`false` marks the field required in UI, but runs are not blocked if empty). |
| `scope` | `"plugin" \| "project" \| "user"` | no | Accepted, unread. |

Members of the **same Plugin Pack** with identical declared network origins (including `network_configurable` keys) share one stored value per key so the analyst enters it once; each plugin still receives only keys its own manifest declares. Storage and encryption rules are in [Sandbox & security](../develop/security.md#secret-handling).

## Always-available `ctx` members

`ctx.params`, `ctx.progress`, `ctx.signal`, `ctx.onCancel`, `ctx.run`, `ctx.input`, `ctx.retain`, and `ctx.retainExcerpt` require no scope declaration. See [SDK — Always-present members](../develop/sdk.md#always-present).

## See also

- [Plugin manifest schema](plugin-schema.md) · [SDK, `ctx` & lifecycle](../develop/sdk.md) · [Sandbox & security](../develop/security.md)
