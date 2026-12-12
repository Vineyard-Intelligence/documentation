# Plugin manifest schema

Field-by-field reference for `plugin.schema.json` (`$id: https://vineyard.run/schemas/plugin.json`, JSON Schema draft 2020-12). For authoring guidance and worked examples, see [Plugin manifests & packs](../develop/plugin-manifest.md).

## Top-level properties

`additionalProperties: false`. **Required:** `identifier`, `content_type`, `name`, `version`, `description`, `platforms`, `io`, `scopes`, `lifecycle`.

| Property | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `identifier` | string | yes | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}plugins\.[a-z0-9_]+$` | Reverse-DNS id, e.g. `run.vineyard.plugins.rdap_ip`. |
| `content_type` | string | yes | `const: "vineyard:plugin"` | Document discriminator. |
| `name` | string | yes | 1–128 chars | Display name. |
| `version` | string | yes | `^\d+\.\d+\.\d+(?:[-+].+)?$` | SemVer string. |
| `description` | string | yes | 1–1024 chars | Concise summary (also shown to the AI agent). |
| `author` | object | no | `{ name?, url?, contact? }` (`additionalProperties: false`) | Authorship metadata (`url` is `format: uri`). |
| `license` | string | no | — | SPDX license id, e.g. `MIT`. |
| `icon` | string | no | — | [Lucide](https://lucide.dev/icons/) icon name shown in the Marketplace pack detail. |
| `thumbnail_url` | string | no | ≤512 chars; repo-relative path (no leading `/`, `.`, `..`) | Card thumbnail (e.g. `assets/thumbnail.png`), resolved at the pinned commit. 1:1 PNG/WebP, 256×256 recommended, ≤256 KB. Absolute URLs are rejected. |
| `marketing_url` | string | no | `format: uri` | Landing page URL. Accepted, not read by the app. |
| `latest_url` | string | no | `format: uri` | Accepted, not read; updates compare the registry catalog's `version` ([Publishing & updates](../develop/publishing.md#updates)). |
| `platforms` | object | yes | see [platforms](#platforms) | Per-platform execution config. |
| `io` | object | yes | see [io](#io) | Consumed and produced Type Pack entity types. |
| `params` | object | no | see [params](#params) | JSON Schema for the pre-run form. |
| `scopes` | object | yes | see [scopes](#scopes) | Declared permissions (`ctx` capability surface). |
| `lifecycle` | object | yes | see [lifecycle](#lifecycle) | Task execution metadata. |

## platforms

`additionalProperties: false`, `minProperties: 1`.

| Property | Type | Req. | Allowed values | Meaning |
|---|---|---|---|---|
| `primary` | string | no | `web`, `desktop` | `desktop` marks the plugin desktop-only (greyed out on web). `web` or omitted runs on both. |
| `web` | object | no | see [platforms.web](#platformsweb) | Required by the host today (a pack member may inherit the pack's `platforms.web`). |
| `desktop` | object | no | `{ runtime: "sandbox-js"|"native"|"subprocess", entry, fallback? }` | **Deferred / unread.** Plugins run from `platforms.web` on desktop as well. |

### platforms.web

`additionalProperties: false`. **Required:** `runtime`, `entry`.

| Property | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `runtime` | string | yes | `sandbox-js`, `web-proxy` | Only `sandbox-js` ships today; `web-proxy` is deferred. |
| `entry` | string | yes | Repo-relative path (`/`-separated `[A-Za-z0-9._-]+`, no `.` or `..`) | Module path inside the pinned commit, e.g. `dist/pack.mjs`. Absolute URLs and `inline` are rejected. |
| `proxy_endpoint` | string | cond. | `format: uri` | Required for deferred `web-proxy`; must match the sole `scopes.network` entry. |
| `fallback` | string | no | `desktop`, `none` (default `none`) | Deferred / unread. |

## io

`additionalProperties: false`. **Required:** `consumes`, `produces`. An empty `consumes` array makes the plugin a whole-graph action rather than a per-node action.

| Property | Type | Req. | Items | Meaning |
|---|---|---|---|---|
| `consumes` | array | yes | [`typeRef`](#typeref) | Input node types. |
| `produces` | array | yes | [`typeRef`](#typeref) | Output node types. |

### typeRef {#typeref}

`additionalProperties: false`. **Required:** `typepack`, `category`, `name`. At runtime, `Node.type` is `"<category>.<name>"`.

| Property | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `typepack` | string | yes | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}typepacks\.[a-z0-9]+(?:[._-][a-z0-9]+)*$` | Owning Type Pack identifier (not version-pinned yet). |
| `category` | string | yes | — | Type category, e.g. `infrastructure`. |
| `name` | string | yes | — | Type name, e.g. `ip_address`. |
| `as` | string | no | — | Accepted by the schema; not read by the run form yet. |

## params

JSON Schema (draft 2020-12) describing the pre-run form; submitted values arrive as `ctx.params`. Open object (`additionalProperties` allowed).

| Property | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `type` | string | no | `const: "object"` | Always an object schema. |
| `properties` | object | no | — | Field definitions. Set `format: "file"` for a file drop zone (`type: "array"` for multi-select, `accept` for MIME filtering; capped at 25 MB/file, 250 MB/run, 50 files — see [Plugin manifests & packs](../develop/plugin-manifest.md#params)). |
| `required` | array | no | `string[]` | Required field names. |

!!! warning "No secrets in params"
    Never put API keys or credentials in `params`. Declare them in [`scopes.config`](scopes.md#config) with `secret: true`.

## scopes

`additionalProperties: false`. Every key is optional; omitted scopes leave the corresponding `ctx` members `undefined`. See the [Scopes reference](scopes.md) for all field tables and verb-to-`ctx` mappings.

| Property | Type | Meaning |
|---|---|---|
| `graph` | `string[]` (unique) | Node/edge verbs (`node:read|create|update|delete`, `edge:read|create|update|delete`). |
| `network` | `networkScope[]` | Fixed external endpoints (`{ endpoint, methods, purpose? }`). |
| `network_configurable` | `configurableNetworkScope[]` | Analyst-configured URL endpoints (`{ config_key, methods, purpose?, schemes? }`). |
| `web_probe` | `{ purpose? }` | **Desktop only.** Anonymous single-request probe (`ctx.net.probe`). |
| `services` | `("rdap"|"telegram")[]` | Vineyard-operated services called by name via `ctx.service`. |
| `config` | `configValue[]` | Analyst-entered settings and secrets exposed via `ctx.config`. |

## lifecycle

`additionalProperties: false`. All fields optional.

| Property | Type | Allowed values / default | Host status |
|---|---|---|---|
| `timeout_ms` | integer | Default 10 min (`600000`), cap 60 min (`3600000`) | **Enforced** (not yet in `plugin.schema.json`; manifests may still declare it). See [SDK & lifecycle](../develop/sdk.md#lifecycle). |
| `long_running` | boolean | Default `false` | Accepted, unread. |
| `controls` | `string[]` | `pause`, `resume`, `cancel`, `retry`, `progress` | Accepted, unread (Tasks panel only exposes Stop). |
| `progress` | string | `none` (default), `determinate`, `indeterminate` | Accepted, unread. |
| `persistence` | string | `ephemeral` (default), `opt-in`, `always` | Accepted, unread. |
| `states` | `string[]` | `queued`, `running`, `waiting`, `paused`, `cancelled`, `succeeded`, `failed` | Accepted, unread. |

## See also

- [Plugin manifests & packs](../develop/plugin-manifest.md) — walkthrough and worked examples
- [Scopes reference](scopes.md) — full scope fields and `ctx` mapping
- [SDK, `ctx` & lifecycle](../develop/sdk.md) — runtime API and credential headers
- [Registry entry schemas](registry-schema.md) — how published packs are indexed
