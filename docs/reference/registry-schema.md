# Registry entry schemas

Field-by-field reference for catalog rows in `community-pluginpacks.json`, `community-typepacks.json`, and `community-skillpacks.json` (`additionalProperties: false` on all three). Each row is a metadata-only pointer to `repo@ref/path`; the pack document and bundle live in the author's repository. For submission steps, CI rules, and sample JSON rows, see [Distribution, publishing & updates](../develop/publishing.md).

Canonical schemas:
[`registry-plugin-entry.schema.json`](https://registry.vineyard.run/schemas/registry-plugin-entry.schema.json) ·
[`registry-typepack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-typepack-entry.schema.json) ·
[`registry-skillpack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-skillpack-entry.schema.json)

## Common fields {#common-fields}

Shared by all three entry kinds. **Required:** `identifier`, `content_type`, `name`, `author`, `summary`, `repo`, `ref`, `path`.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `identifier` | string | yes | Reverse-DNS primary key matching the pinned document (`plugins\|pluginpacks`, `typepacks`, or `skillpacks`), unique across all three catalogs. |
| `content_type` | string | yes | `vineyard:plugin` / `vineyard:pluginpack`, `vineyard:typepack`, or `vineyard:skillpack`. |
| `name` | string | yes | Display name, 1–128 chars. |
| `author` | string | yes | Author handle (matched with repo owner's GitHub ID against `verified-authors.json`). |
| `summary` | string | yes | One-line card summary (≤250 chars), exact match with the pinned document's `summary`. |
| `repo` | string | yes | GitHub `owner/name`. |
| `ref` | string | yes | **Immutable commit SHA** (40- or 64-hex) on a branch or tag of `repo`. Tags and branches are rejected. |
| `path` | string | yes | Path to the manifest / pack JSON inside `repo@ref`. |
| `version` | string | no | SemVer mirror of the pinned document's `version`. |
| `thumbnail_url` | string | no | Card thumbnail. For Plugin Packs, must be a repo-relative path resolved at `repo@ref`; schema accepts URI string on Type/Skill Pack entries. |
| `verified` | boolean | no | **CI-set** (`default: false`): `true` only when `identifier` namespace, `author`, and repo owner's `github.id` match `verified-authors.json`. |
| `status` | object | no | Present only on delisted packs: `{ state: "deprecated" \| "withdrawn", reason, since, replacement? }`. See [Taking a pack down](../develop/publishing.md#taking-a-pack-down). |

!!! info "Derived vs. declared fields"
    Fields marked **Derived (CI)** below are recomputed by CI from the pinned document and rejected on mismatch. `categories` and `applies_to` are copied from the document by the author (not recomputed by CI). `typepacks` and `requires` are declared by the author and checked against the catalog.

## Plugin entry fields {#plugin-entry}

Additional fields on a `community-pluginpacks.json` row.

| Field | Type | Meaning |
|---|---|---|
| `platforms` | `string[]` | **Derived (CI):** platform keys declared under `platforms` (`web`, `desktop`), excluding `primary`. |
| `scopes_summary` | object | **Derived (CI):** `{ network, graph_write, secret_config }` booleans (`network` covers `network`, `network_configurable`, and `web_probe`). |
| `plugin_count` | integer ≥1 | **Derived (CI):** number of plugins in a pack (`1` or omitted for a single plugin). |
| `desktop_only` | `"all" \| "some"` | **Derived (CI):** omitted when no member is desktop-only. |
| `icon` | string | **Derived (CI):** manifest `icon` if it is a kebab-case [lucide](https://lucide.dev/icons/) name. |
| `services` | `("rdap" \| "telegram")[]` | **Derived (CI):** Vineyard services called via `ctx.service`. |
| `typepacks` | `string[]` | **Declared:** Type Pack identifiers referenced by `io.consumes`/`io.produces` (used for co-install offers). |

## Type Pack entry fields {#type-pack-entry}

Additional fields on a `community-typepacks.json` row.

| Field | Type | Meaning |
|---|---|---|
| `categories` | `string[]` | Distinct `types[].category` values (`^[a-z][a-z0-9_]*$`), used for Marketplace filtering. Copy from the document (not recomputed by CI). |
| `type_count` | integer ≥1 | **Derived (CI):** `types.length`. |
| `icon` | string | **Derived (CI):** first type's `icon` if it is a kebab-case lucide name. |

## Skill Pack entry fields {#skill-pack-entry}

Additional fields on a `community-skillpacks.json` row.

| Field | Type | Meaning |
|---|---|---|
| `applies_to` | `string[]` | Qualified node types (`category.name`) the playbook targets. Copy from the document (not recomputed by CI). |
| `section_count` | integer ≥0 | **Derived (CI):** `sections.length`. |
| `requires` | `string[]` | **Declared:** live Plugin Pack identifiers used by the playbook (offered for co-install). |

## See also

- [Distribution, publishing & updates](../develop/publishing.md) — PR workflow, CI checks, and sample entry JSON
- [Plugin manifest schema](plugin-schema.md) · [Type Pack schema](typepack-schema.md) · [Scopes reference](scopes.md)
