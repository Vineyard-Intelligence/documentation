# Type Pack schema

Field-by-field reference for `typepack.schema.json` (`$id: https://vineyard.run/schemas/typepack.json`, JSON Schema draft 2020-12). For authoring guidance and worked examples, see [Type Packs](../develop/typepacks.md).

## Top-level object

`additionalProperties: false`. **Required:** `identifier`, `name`, `content_type`, `version`, `summary`, `description`, `types`.

| Field | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `identifier` | string | yes | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}typepacks\.[a-z0-9]+(?:[._-][a-z0-9]+)*$` | Reverse-DNS id, e.g. `run.vineyard.typepacks.infrastructure`. |
| `content_type` | string | yes | `const: "vineyard:typepack"` | Document discriminator. |
| `name` | string | yes | 1–128 chars | Display name. |
| `version` | string | yes | `^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$` | Content SemVer (MAJOR = breaking type change). |
| `summary` | string | yes | 1–250 chars, one line | Card summary line ([Publishing](../develop/publishing.md#pack-page)). |
| `description` | string | yes | 1–16,000 chars | Pack page in Markdown. |
| `authors` | object[] | no | `{ name, email?, url? }` (`additionalProperties: false`) | Attribution list (`name` required). |
| `license` | string | no | — | SPDX expression, e.g. `Apache-2.0`. |
| `marketing_url` | string | no | `format: uri` | Landing page URL. |
| `thumbnail_url` | string | no | `format: uri` | Card icon / thumbnail. |
| `types` | [`entityType`](#entity-type-types)[] | yes | `minItems: 1` | Node entity type definitions. |

`identifierSegment` (used by `category`, `name`, and property keys): `^[a-z][a-z0-9_]*$`, max 31 chars.

## Entity type (`types[]`) {#entity-type-types}

`additionalProperties: false`. **Required:** `category`, `name`, `label_property`, `properties`. The qualified type id stored in `Node.type` is `<category>.<name>`.

| Field | Type | Req. | Constraints | Meaning |
|---|---|---|---|---|
| `category` | identifierSegment | yes | snake_case, ≤31 | Grouping namespace, e.g. `infrastructure`. |
| `name` | identifierSegment | yes | snake_case, ≤31 | Type name within the category, e.g. `ip_address`. |
| `display_name` | string | no | — | Human label. |
| `description` | string | no | — | What the type represents. |
| `label_property` | string | yes | Must name a non-optional key in `properties` | Default display label key. |
| `icon` | string | no | URI → [lucide](https://lucide.dev/icons/) kebab-case name → glyph/emoji | Node icon; omitted renders color only. |
| `color` | string | no | `^#[0-9a-fA-F]{6}$` | Node color; omitted derives a stable color from `category.name`. |
| `properties` | object | yes | `minProperties: 1`; values are [`property`](#property-object) | Property key → schema map. |
| `identity_properties` | `string[]` | no | `minItems: 1`, unique; keys in `properties` | De-duplication identity keys; defaults to `[label_property]`. |
| `label_template` | string | no | `{key}` placeholders referencing `properties` | Composite display label (e.g. `"{username} · {platform}"`); falls back to `label_property` if any referenced field is empty. Display only. |

## Property object {#property-object}

`additionalProperties: false`. **Required:** `type`.

| Field | Type | Req. | Constraints / default | Meaning |
|---|---|---|---|---|
| `type` | enum | yes | see [Property `type` enum](#property-type-enum) | Logical property type. |
| `description` | string | no | — | Human description. |
| `optional` | boolean | no | default `false` | Write explicitly on every property: node creation refuses a missing key only when `"optional": false` is stated explicitly. |
| `case_insensitive` | boolean | no | default `false` | Fold case during de-duplication (storage/display keep raw text). Cannot pair with `normalize: crypto_address`, `hex`, or `url`; pair with `hostname`, `ip`, `cidr` for older-app fallback. |
| `normalize` | enum | no | `crypto_address`, `hex`, `hostname`, `ip`, `cidr`, `url` | Named de-duplication rule (see [`normalize` rules](#normalize-rules)). |
| `duplicate_key` | boolean | no | default `false`; scalar outside identity | Marks a secondary canonical field (e.g. `e164` on a phone number) whose matches are flagged as duplicates without auto-merging. |
| `default` | any | no | — | Accepted, unread by the app. |
| `validator` | object | no | see [validator](#validator-object) | Validation constraints. |
| `enum` | array | cond. | `minItems: 1`; `string\|number\|boolean` | **Required when `type: "enum"`.** |
| `reference` | object | cond. | `{ target: string }` (`category.name` or `*`) | **Required when `type: "reference"`.** |

### `normalize` rules {#normalize-rules}

Storage and display always keep the written value; these rules apply only to de-duplication comparison (and to agent `common_ground` / `aggregate_values`, matched by property name across installed types — declare only on property names with consistent meaning across packs).

| Rule | Comparison folding |
|---|---|
| `hostname` | Lower case, drop one trailing dot, IDNA UTS #46 punycode (never reinterpreted as IPv4). |
| `ip` | IPv6 to RFC 5952 (IPv4-mapped keeps dotted tail); zero-padded IPv4 collapsed only when leading-zero octets are `000`–`007` (avoids octal ambiguity like `010`). |
| `cidr` | Address folded as `ip`, plus prefix length (host bits not cleared). |
| `url` | `http`/`https`/`ftp`/`ws`/`wss`: lower-case scheme/host, punycode host without trailing dot, strip default port, resolve `.`/`..`, RFC 3986 percent-encoding; path/query/fragment keep case. |
| `crypto_address` | Lower-cases `0x`+40 hex (EIP-55), valid-checksum bech32/bech32m (`bc`, `tb`, `bcrt`, `ltc`, `tltc`, `btg`, `bnb`, `addr`, `addr_test`, `stake`, `stake_test`), TON raw `<wc>:<64 hex>`, and CashAddr payload. Everything else (including Base58) is compared verbatim; never re-encodes. |
| `hex` | 64-hex digests (with or without `0x`) → lower case without `0x`. |

### Property `type` enum {#property-type-enum}

`string` (single-line) · `text` (multi-line) · `number` · `integer` · `boolean` · `date` · `datetime` · `enum` (requires `enum[]`) · `url` · `ip` · `hash` · `email` · `reference` (requires `reference.target`) · `array` · `object`.

!!! warning "No secret types"
    `secret` and `credential` are intentionally omitted. Never store API keys or passwords on nodes or edges.

### `validator` object {#validator-object}

`additionalProperties: false`. All fields optional.

| Field | Type | Meaning |
|---|---|---|
| `regex` | string | Unanchored ECMAScript regex (`^…$` for full match), evaluated in linear time. Skipped for values >4,096 chars or unsupported/complex patterns (lookaround, backreferences, >2,000 chars, >32 nested groups, >2,000 states). |
| `min`, `max` | number | Numeric bounds (enforced). |
| `min_length`, `max_length` | integer ≥0 | String length hints (not enforced by the app). |
| `format` | string | Format hint such as `ipv4` or `sha256` (not enforced by the app). |

## Cross-field rules

- `label_property` must exist in `properties` and be non-optional; `enum` and `reference` are required for their respective types. (Authoring rules — JSON Schema does not enforce them.)
- `normalize` values `crypto_address`, `hex`, and `url` cannot be combined with `case_insensitive: true`.
- For registry CI checks and runtime node-data enforcement, see [Publishing — What CI enforces](../develop/publishing.md#what-ci-enforces) and [Type Packs — What the app checks](../develop/typepacks.md#what-the-app-checks-on-node-data).

## See also

- [Type Packs](../develop/typepacks.md) — authoring guide and worked example
- [Plugin manifest schema](plugin-schema.md) · [Registry entry schemas](registry-schema.md)
