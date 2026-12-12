# Plugin manifests & packs

A plugin manifest (`vineyard:plugin`) defines one plugin's identity, runtime entry, graph types, pre-run form, and permissions. A **Plugin Pack** (`vineyard:pluginpack`) bundles multiple plugins into one file and one registry entry. For exhaustive field constraints, see [Plugin manifest schema](../reference/plugin-schema.md).

## Identity & AI discoverability

Required keys: `identifier` (`<ns>.plugins.<name>`), `content_type` (`"vineyard:plugin"`), `name`, `version` (SemVer), `description`, `platforms`, `io`, `scopes`, `lifecycle`. Optional metadata: `author`, `license`, `icon` (kebab-case [lucide](https://lucide.dev/icons/) name), `thumbnail_url` (repo-relative path).

!!! tip "Write `description` for the AI agent too"
    The AI agent picks plugins from `description` and reads each parameter's `description` (or `title`). Parameter descriptions over 300 characters are truncated to the first sentence in the plugin list until the agent inspects that plugin, so put the essential rule in sentence one.

## Platforms {#platforms}

```json
"platforms": {
  "primary": "web",
  "web": { "runtime": "sandbox-js", "entry": "dist/pack.mjs" }
}
```

Both browser and desktop run `platforms.web` with `runtime: "sandbox-js"` (a pack member without its own `platforms.web` inherits the pack's). Set `primary: "desktop"` for plugins that rely on desktop-only capabilities such as `web_probe`: the web app lists them greyed out under **Desktop only** instead of hiding them. `platforms.desktop`, `web-proxy`, and `fallback` are schema-only deferred fields and are not read by the host.

## `io` — consumes and produces {#io}

```json
"io": {
  "consumes": [
    { "typepack": "run.vineyard.typepacks.infrastructure", "category": "infrastructure", "name": "ip_address" }
  ],
  "produces": [
    { "typepack": "run.vineyard.typepacks.infrastructure", "category": "infrastructure", "name": "netblock" }
  ]
}
```

- **`consumes`** controls where the plugin appears in **Run plugins…**: matching types appear under *Matches selection*; an empty `consumes: []` lists the plugin under *Whole-graph / input via form*. A whole-graph plugin with at least one `params` field is also offered to the AI agent as a query tool.
- **`produces`** is informational (Marketplace chips and Run-panel filter search); it does not restrict what `createNode` may write.

## `params` — pre-run form {#params}

`params` is a JSON Schema (draft 2020-12) rendered before the run and passed to `run(ctx)` as `ctx.params`.

```json
"params": {
  "type": "object",
  "properties": {
    "from": { "type": "string", "description": "Earliest capture date, YYYYMMDD." },
    "limit": { "type": "integer", "description": "Max captures per node (1–500). Default 50." },
    "drop_duplicates": { "type": "boolean", "description": "Keep only the newest capture per digest." }
  }
}
```

The form reads `title`, `description`, `type`, `enum`, and `required` (disabling Run until filled). It does **not** enforce `default`, `pattern`, `minimum`, or `maximum` — and AI-agent calls skip `required` too — so always validate and apply defaults inside `run(ctx)`.

### File fields {#file-fields}

Declare `"format": "file"` to render a drag-and-drop file picker (`"type": "array"` for multi-select; `"accept"` for MIME filtering during drag and pick). `ctx.params.<key>` receives the browser `File` object (or `File[]`), read with `await file.arrayBuffer()`.

- Caps: **25 MB/file**, **250 MB/run**, **50 files**.
- Multi-file picks run in a **single** invocation: iterate one file at a time (avoid `Promise.all` memory spikes), check `ctx.signal.aborted`, and report progress with `ctx.progress.set`.

!!! danger "No secrets in `params`"
    `params` values are recorded with the run. Put API keys and tokens in [`scopes.config`](../reference/scopes.md#config) with `"secret": true`.

## `scopes` & `lifecycle` {#scopes}

```json
"scopes": {
  "graph": ["node:read", "node:create", "node:update", "edge:create"],
  "network": [{ "endpoint": "https://rdap.org/", "methods": ["GET"], "purpose": "Look up IP netblock in RDAP." }]
},
"lifecycle": { "timeout_ms": 60000 }
```

Every `ctx` capability is absent unless declared in `scopes` ([Scopes reference](../reference/scopes.md)). Under `lifecycle`, the host enforces only `timeout_ms` (default 10 min, max 60 min; see [SDK & lifecycle](sdk.md#lifecycle)).

## Bundling multiple plugins (Plugin Packs) {#plugin-packs}

A single ESM bundle can default-export one plugin, an array of plugins, or a `definePluginPack` object — the host normalizes all three with `flattenPlugins`:

```ts
import { definePlugin, definePluginPack } from "./sdk";

export default definePluginPack({
  identifier: "com.example.pluginpacks.recon",
  content_type: "vineyard:pluginpack",
  name: "Recon Pack",
  version: "1.0.0",
  plugins: [definePlugin({ manifest: m1, run: r1 }), definePlugin({ manifest: m2, run: r2 })],
});
```

- **Isolation per member:** Each flattened plugin runs in its own Web Worker with only its own declared scopes.
- **Pack manifest JSON (`vineyard:pluginpack`):** Carries pack-level `identifier` (`<ns>.pluginpacks.<name>`), `name`, `version`, `summary` (≤250 chars), `description` (≤16,000 chars Markdown), `author`, `thumbnail_url`, `platforms.web.entry`, and a `plugins` array of member manifests (whose `identifier`s must match the bundle's `definePlugin` entries). Pack-only fields (`author`, `thumbnail_url`, `marketing_url`, `latest_url`) are omitted on members.
- **Registry projection:** One pack takes one registry row; CI derives `plugin_count` and rolled-up `scopes_summary`. Published packs must be `vineyard:pluginpack` (a lone `vineyard:plugin` cannot carry both `summary` and a Markdown `description` page, so publish even a single plugin as a 1-member pack).
- **Identifier rules:** Every pack must match `<ns>.pluginpacks.<name>` and every member `<ns>.plugins.<name>`. Internal writer IDs (`run.vineyard.agent`, `.merge`, `.retest`, `.value`) are forbidden; the app refuses the whole pack if any identifier violates this.

## See also

- [Plugin manifest schema](../reference/plugin-schema.md) · [Scopes reference](../reference/scopes.md)
- [SDK, `ctx` & lifecycle](sdk.md) · [Distribution, publishing & updates](publishing.md)
