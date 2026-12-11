# Sandbox & security

How Vineyard contains plugin JavaScript: graph writes that are staged for the analyst's review instead of applied, a Web Worker sandbox with no ambient authority, a host-side egress allowlist, and secret-handling rules that keep API keys out of the graph and out of task history.

## What a plugin can reach

A plugin is **third-party code the installing user chose to run**. It can only touch what its [scopes](../reference/scopes.md) declare, on the project it was launched in. A `ctx` member is *absent* unless its scope was granted: a plugin with no graph scope has `ctx.graph === undefined`.

The whole authority a plugin can ask for is six manifest keys: `graph` verbs, `network`, `network_configurable` (an address the analyst sets), `web_probe` (desktop only), `services`, and `config`. `services` names a Vineyard-operated service (`rdap`, `telegram`) the plugin calls through `ctx.service` by name, never by URL: the host fixes the destination and attaches the analyst's own credential.

!!! note "Plugins cannot post chat messages"
    There is no `ctx.message`, and there is no `publish` / `message:post` scope: `publish` is not in the scopes schema, the app ignores it and grants nothing, so remove it.

## Graph writes are staged, not applied

`ctx.graph`'s write methods do not call the API. Reads come from the live graph, so the plugin sees the real graph, while its creates, updates and deletes accumulate as a **change set** belonging to that one run (`ctx.run.runId`).

By default, nothing reaches the project until the analyst opens that change set and approves it — per item, with anything they uncheck excluded. The approved items are then applied under the analyst's own account. Other runs and collaborators may have changed the graph since the edits were staged, so each item is applied independently and ends as **applied / skipped / failed** — "delete an already-deleted node" is a recorded skip, not a failed batch.

The exception is a run the AI agent launched while the analyst has the agent set to **Apply automatically** (see [Review and apply](../guide/tasks.md#review-and-apply) in the AI agent settings). Its change set is applied at the end of the agent's turn without the analyst opening it. What still waits for review: a change set that removes or overwrites something, together with every change set staged after it in that turn, while **Stop and ask before anything is removed or overwritten** is on (the default); and the items the independent check holds back, when **Have an independent check test each inference** is on. Whatever the settings, a change set the server could not write in full waits too, and so does a later change set in that turn that links to one of its new nodes that was not created, and a change set whose links point at nodes another change set still waiting for review would create. Runs started from the Run plugins panel always wait for review.

A plugin can never do more than the analyst who approves its changes is allowed to do.

!!! tip "Bulk ops and review"
    Whole-graph plugins (e.g. **Korean Roulette**, **Thanos Snap**) call `ctx.graph.deleteNodes(ids[])` or `ctx.graph.deleteEdges(ids[])`. Each affected node or edge is staged as its own reviewable item, so a mass-delete arrives as one change set the analyst can trim item by item before approving.

## The Web Worker sandbox

Plugin `main.js` runs in a **dedicated module Web Worker**, not on the page. Inside that worker there is:

- no `DOM` and no `window`,
- no `localStorage` / `sessionStorage`,
- no IndexedDB, Cache Storage, `BroadcastChannel`, `navigator.storage` (including the origin-private file system), Web Locks or service-worker registration,
- no account token, cookie, or session of any kind,
- no network of its own: `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource` and a nested `new Worker` are all refused,
- no code but its own module: an `import()` of any other module, `eval`, `new Function`, compiling WebAssembly and `URL.createObjectURL` are all refused.

The worker runs exactly the code the registry reviewed. Before a plugin runs, the app fetches the plugin's code module, checks its bytes against the SHA-256 the registry recorded for that module, and hands the worker those bytes and nothing else. Code whose bytes do not match is not run, and the run fails with `<plugin> was not run: its code does not match the registry's digest`. The digest is of the bytes GitHub holds at the pinned commit, so the CDN cannot vouch for itself. A pack approved before the registry recorded code digests is checked by its listing, as its document is. While the registry is unreachable, the app checks against the digests this device kept from the last time the registry listed the pack (see [distribution](distribution.md#verification)).

The storage block is applied before the pack's code is imported and, unlike the network block, holds under `vite dev` too: `indexedDB`, `caches` and `BroadcastChannel` are `undefined`, and the methods of `navigator.storage` and `navigator.locks`, and service-worker registration, throw a `SecurityError` (`not available to plugins`). In a browser where it cannot be applied the plugin does not load, and the run fails with "the plugin sandbox could not block site storage in this browser". `URL.createObjectURL` is refused the same way, in `vite dev` too; `Blob` itself works. Keep a run's state in memory.

Staging, egress, progress and notifications live on the main thread, in the **HostBridge**. The worker reaches it through a [Comlink](sdk.md) proxy shaped exactly like the granted scopes, so every request goes through `ctx.net.fetch`, `ctx.service`, or `ctx.net.probe` on desktop. Desktop runs the same plugin in the same worker.

!!! warning "Direct `fetch` and `import()` work in dev only"
    The dev server (`vite dev`) does not enforce the worker's network block or its code block, so a pack that calls `fetch` or `import()` directly works in dev and fails in production. Use `ctx.net.fetch`, and bundle everything the pack needs into its one module.

```ts
// Inside the worker, ctx is a Comlink proxy of the main-thread HostBridge.
// No fetch, no DOM, no token. graph/net exist only if their scope was granted.
export default definePlugin({
  manifest: { /* … */ },
  async run(ctx) {
    // ctx.run.runId  -> groups every write into this one reviewable change set
    // ctx.graph?.list?() present only because node:read was granted
  },
});
```

## Egress is allowlisted on the host side

Every `ctx.net.fetch` is checked on the host against the manifest's declared `network` endpoints, and the addresses the analyst set for its `network_configurable` entries, before the request is made:

| Rule | Effect |
|---|---|
| The **parsed origin** must match — protocol, host and port | a different host, protocol or port is refused, even if the URL starts with the declared one |
| A path prefix matches on a **segment boundary** | a scope of `https://h/v1` covers `/v1/search`, and does not cover `/v1beta` |
| The method must be in the scope's `methods` list | a `GET`-only endpoint cannot be `POST`ed to; an empty `methods` list allows every method |
| A URL that will not parse **denies** | — |
| A configured address must be **usable** | it is a URL setting the same plugin declares, set by the analyst, with a scheme the entry allows (https by default) and no user name, password, query or fragment. It is not the Vineyard backend's origin, and in the web app it is not an `http` address off `localhost`, which the browser would block from the https page. Until then the entry grants nothing, and the refusal names the setting. The plugin cannot write its own settings |
| A URL on the **Vineyard backend's origin** is refused | whatever the manifest declares or the analyst configures, and on any path of that origin. Graph writes reach the backend only through [staging](#graph-writes-are-staged-not-applied). A redirect to that origin or a `ctx.net.probe` of it is not refused, and carries none of the analyst's credentials |

Requests are sent without the analyst's cookies and without a `Referer` header (`no-referrer`), and cancelling the run aborts anything still in flight. Headers you set, including `Authorization`, reach the endpoint as written.

A `sandbox-js` plugin may declare several `network` endpoints; each is checked this way. The schema's one-entry `proxy_endpoint` rule belongs to the deferred `web-proxy` runtime and is not enforced (see [scopes](../reference/scopes.md) and [plugin manifest](plugin-manifest.md)).

### Desktop

On desktop, declared endpoints are reachable even if they send no CORS headers. That stops at the analyst's own network:

- An endpoint addressed as `localhost` or by a loopback or private-network IP address (e.g. `http://127.0.0.1:9200`) is left out and still needs the server's own CORS headers.
- A name that resolves to such an address is judged on each response, by the address the connection reached. The response is refused unless the server itself allows `app://vineyard` or `*`. The request carries no `Origin` here, so a server that only answers CORS when it sees one does not qualify. The analyst can add the endpoint's origin, as the manifest wrote it, under **Additional trusted origins** in Desktop Settings.
- An address the analyst sets for a `network_configurable` entry is treated exactly the same way: it is waived for the open project while it is the address, and not for the analyst's own network. For a server there, such as an internal MISP or OpenCTI, the plugin's settings field offers to add its origin to **Additional trusted origins**, behind the same confirmation dialog. That list is not per project: an origin on it is waived in every project, for the app and for every plugin whose endpoints include it, until it is removed in Desktop Settings.

Judging a response takes one from the network, so a plugin's requests to an endpoint that gets this treatment skip the HTTP cache, whatever `Cache-Control` the plugin sets, and a plugin that repeats a request pays for it each time, rate limits included. An origin that is also a built-in AI provider or on the analyst's list keeps the cache.

This limits what a plugin can read, not what it can send: a request may already have reached the server by the time its response is judged. Behind a proxy the app sees the proxy's address and not the target's, so names are not judged there. IPv6 unique-local addresses (`fc00::/7`) do not count for a name, because some proxy tools answer every name from that range.

`ctx.net.probe` (the `web_probe` scope) exists only on desktop: an anonymous cross-origin request made by the desktop app itself, for reading sites that decline CORS. It follows no redirects, blocks loopback and private-network targets, and is capped in size and time. In the web build `ctx.net.probe` is absent, so the plugin must fall back.

## Secret handling

API keys and secrets must **never** land in a task record or in AI-conversation history.

1. **A secret goes to the plugin that declared it.** A `config` value with `secret: true` reaches the plugin as `ctx.config[key]` at run time — a plugin only gets the keys its own manifest declared. The flag masks the field wherever the value is entered: the plugin's **Settings (x/y set)** block in the Run plugins panel, or **Settings → Keys & Secrets** under **Plugin keys**. Members of one pack that declare the same key and call the same network origins share one value, entered once; each plugin still receives only the keys it declares. The value is encrypted by the OS keychain on desktop; in the browser it is kept in that tab only and has to be re-entered after the tab closes; on a desktop that cannot encrypt it is kept for that session only. Both places say whether the value will be kept.
2. **Secrets are not params.** Never put credentials in `params`: the run form's values are recorded in the task. Declare credentials as `scopes.config` with `secret: true` instead — those are never written to a task record or an AI conversation.
3. **Type Packs may not declare secret property types.** A `secret` / `credential` property type is a **hard schema rejection** (see [Type Packs](../guide/typepacks.md)).
4. **Kept per account.** Config values and keys are kept separately for each account on the device: another account signing in on the same device does not get them, signing out keeps them, and deleting the account removes them. This separates accounts inside Vineyard; it is not protection against someone with direct access to the computer.

## Next / See also

- [Scopes reference](../reference/scopes.md) — the only authority a plugin gets, and how it maps to `ctx`
- [SDK](sdk.md) — the `ctx` surface and the Comlink proxy
- [Plugin manifest](plugin-manifest.md) — declaring platforms, `proxy_endpoint`, and scopes
- [Lifecycle](lifecycle.md) — the task states a run moves through, and how cancel unwinds one
- [Architecture](architecture.md) — where the bridge, worker, and server sit
