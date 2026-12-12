# Sandbox & security

How VINEYARD isolates third-party plugin code: staged graph writes, a restricted Web Worker sandbox, a host-enforced egress allowlist, and per-account secret handling.

## Graph writes are staged, not applied {#graph-writes-are-staged-not-applied}

`ctx.graph` reads come from the live graph, while creates, updates, and deletes accumulate into a per-run **change set**. Nothing mutates the project until the analyst reviews the items and clicks **Apply** under their own account. Each item applies independently (`applied` / `skipped` / `failed`), so concurrent edits by collaborators do not fail an entire batch. Bulk calls (`deleteNodes`, `deleteEdges`) still stage one reviewable item per entity.

The only exception is a plugin launched by the AI agent when **Apply automatically** is enabled — and even then, destructive/overwrite sets, independent-check holds, and failed or dependent sets still pause for review (see [AI agent — Review and apply](../guide/ai-agent.md#review-and-apply)). Runs from the Run plugins panel always require manual approval.

## The Web Worker sandbox {#the-web-worker-sandbox}

Each plugin runs in a dedicated module Web Worker with:

- **No DOM or `window`**, no account tokens, cookies, or session data.
- **No site storage:** `localStorage`, `sessionStorage`, IndexedDB, Cache Storage, `BroadcastChannel`, `navigator.storage`, Web Locks, and service workers are blocked (`undefined` or `SecurityError`), and `URL.createObjectURL` is refused (`Blob` still works). If a browser cannot enforce storage blocking, the plugin is refused.
- **No direct network:** `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, and nested `new Worker` are refused. All egress goes through the main-thread **HostBridge** via `ctx.net.fetch`, `ctx.service`, or `ctx.net.probe` (desktop).
- **No dynamic code loading:** external `import()`, `eval`, `new Function`, and WebAssembly compilation are refused. The host verifies the module's SHA-256 against `registry/approved-*.json` before passing its bytes to the worker (see [Verification](publishing.md#verification)).

!!! warning "`vite dev` does not enforce network or `import()` blocks"
    Storage blocking holds in dev builds, but network and code-loading blocks are enforced only in built/packaged apps. Always route HTTP through `ctx` and bundle everything into one file.

## Egress allowlist {#egress}

Every `ctx.net.fetch` call is checked on the host before dispatch against `scopes.network` and analyst-set `scopes.network_configurable` addresses:

| Rule | Effect |
|---|---|
| **Parsed origin** (scheme, host, port) | Must match exactly. |
| **Path prefix** | Matched on whole path segments (`/v1` allows `/v1/search`, not `/v1beta`). |
| **HTTP method** | Must appear in `methods` (empty array allows all five verbs). |
| **Configurable URL** | Must come from the plugin's own `url` config key, use an allowed scheme (`https` by default; `http` off `localhost` is blocked on web), and contain no credentials, query, or fragment. |
| **Vineyard backend origin** | Always refused, regardless of manifest or config. |

Requests are sent with **no cookies** and `referrerPolicy: "no-referrer"`, and abort when the run is cancelled. Request headers you set (including `Authorization`) pass through; requests carrying headers or a body never follow 3xx redirects.

### Desktop CORS & private networks {#desktop}

In the desktop app, declared `network` and `network_configurable` endpoints are reachable without CORS headers — **except** `localhost`, loopback, and private-network addresses (or hostnames resolving to them). Those still require CORS headers unless the analyst explicitly trusts the origin under **Desktop Settings → Additional trusted origins** (applies across all projects until removed).

Requests to CORS-waived plugin origins bypass the HTTP cache so each response's resolved IP can be checked (origins on the built-in AI list or Additional trusted origins keep caching). Behind a proxy, hostname IP checks see the proxy address instead, and IPv6 ULA (`fc00::/7`) is ignored for hostname checks.

`ctx.net.probe` (`web_probe`, desktop only) makes anonymous single requests to arbitrary public hosts, refuses loopback/private targets, strips credentials, and does not follow redirects.

## Secret handling {#secret-handling}

- **`scopes.config` with `secret: true`:** Masks input fields (in Run plugins Settings and **Settings → Keys & Secrets**) and keeps values out of task records and AI chat history. The value **is** delivered to the declaring plugin via `ctx.config[key]` so it can call its API.
- **Pack-level sharing:** Members of the same Plugin Pack that declare the same key and call the exact same set of network origins (including `network_configurable` keys) share one stored value; each plugin still receives only keys its own manifest declares.
- **Storage & account separation:** Stored per signed-in account — encrypted in the OS keychain on desktop (session-only if the OS cannot encrypt), and tab-session-only in the browser. Deleting an account deletes its stored keys. (This separates Vineyard accounts on a device, not OS-level access.)
- **Forbidden elsewhere:** Never put credentials in `params` (recorded with the task) or in Type Pack properties (`secret`/`credential` types are rejected).

## See also

- [Scopes reference](../reference/scopes.md) · [SDK, `ctx` & lifecycle](sdk.md) · [Distribution, publishing & updates](publishing.md)
