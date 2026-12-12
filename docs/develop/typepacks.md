# Type Packs

A Type Pack (`vineyard:typepack`) defines the **node entity types** that graphs and plugins use. Edges have no type; relationships are free-text labels. For every schema field and normalization rule, see [Type Pack schema](../reference/typepack-schema.md).

## Document & entity structure

```jsonc
{
  "identifier": "com.example.typepacks.infrastructure",
  "content_type": "vineyard:typepack",
  "version": "1.0.0",
  "name": "Infrastructure",
  "summary": "Network infrastructure entities.",
  "description": "## What it models\n\n…",
  "license": "Apache-2.0",
  "types": [
    {
      "category": "infrastructure",      // snake_case, <=31 chars
      "name": "ip_address",              // qualified type: infrastructure.ip_address
      "display_name": "IP Address",
      "icon": "network",                 // URI -> lucide kebab-case -> glyph/emoji
      "color": "#60a5fa",                // optional; derived from category.name if omitted
      "label_property": "ip_address",    // must exist in properties and be optional: false
      "properties": {
        "ip_address":   { "type": "ip", "optional": false, "normalize": "ip", "case_insensitive": true },
        "country_code": { "type": "string", "validator": { "regex": "^[A-Z]{2}$" }, "optional": true },
        "asn":          { "type": "integer", "validator": { "min": 1, "max": 4294967295 }, "optional": true }
      }
    }
  ]
}
```

- **`label_property`** chooses the default display label (must be non-optional).
- **`identity_properties`** (optional) lists keys that jointly identify one entity for de-duplication (defaults to `[label_property]`, e.g. `["username", "platform"]` for `identity.account`).
- **`label_template`** (optional) formats display labels from multiple keys (e.g. `"{username} · {platform}"`), falling back to `label_property` if any referenced field is empty. Display only.

## Property types & validators

Declare explicit `type` and `optional` on every property (`"optional": false` is required for create-time rejection — omitting `optional` marks the field `*` in the UI without rejecting empty creates). `default` is accepted as documentation only. Never model secrets or credentials as node properties.

=== "enum"

    ```json
    "malware_type": { "type": "enum", "enum": ["trojan", "ransomware", "worm"], "optional": false }
    ```

=== "reference"

    ```json
    "observed_on": { "type": "reference", "reference": { "target": "infrastructure.ip_address" }, "optional": true }
    ```

=== "validator"

    ```json
    "cve_id": { "type": "string", "validator": { "regex": "^CVE-\\d{4}-\\d{4,}$" }, "optional": false }
    ```

### What the app checks on node data {#what-the-app-checks-on-node-data}

When a plugin, the AI agent, or the Properties panel writes a node, the app validates written fields (plus required keys on create; for agent `updateNode`, only changed fields):

- **`type`** — runtime type match (`string`/`text`/`hash`/`url`/`email`/`ip`/`date`/`datetime` → string; `integer` → whole number; `number` → finite number; `boolean`, `array`, non-array `object`; `reference` is unchecked).
- **`enum`** — must match a listed choice.
- **`validator.regex`** — unanchored ECMAScript regex (use `^…$` for full match), run in linear time. Values >4,096 chars or unsupported/complex patterns (lookaround, backreferences, >2,000 chars, >32 nested groups, >2,000 states) are **skipped unchecked**. Write clear property `description`s (≤280 chars): refusal messages quote `description`, never the raw regex.
- **`validator.min` / `max`** — numeric bounds.
- **`"optional": false`** — non-blank on create.

`min_length`, `max_length`, `format`, undeclared keys, and blank values (`null`/`""`) are not enforced.

## Identity, normalization & de-duplication

- **Exact qualified type:** `Node.type` and plugin `io.consumes`/`io.produces` use `"<category>.<name>"`. Creating a node whose type no installed pack defines is refused.
- **`case_insensitive` vs `normalize`:** Use `case_insensitive: true` where case never distinguishes entities (handles, domains, emails, hex digests) — never on Base58 crypto addresses or URL paths. For mixed or structured formats, use `normalize` (`hostname`, `ip`, `cidr`, `url`, `crypto_address`, `hex`); pair `case_insensitive: true` with `hostname`/`ip`/`cidr` for fallback, never with the other three. Exact folding rules live in [Type Pack schema — `normalize` rules](../reference/typepack-schema.md#normalize-rules).
- **`duplicate_key: true`:** Marks a post-creation canonical field (e.g. phone `e164`) so matching nodes are flagged as duplicates without auto-merging on write.

## Versioning

`version` is content SemVer. **MINOR/PATCH** are additive/fixes. **MAJOR** marks renamed or removed types: existing nodes keep their stored `type` string (and `Node.type_pack` records `"<identifier>@<version>"`). Because plugin `typeRef`s do not pin a Type Pack version yet, treat MAJOR bumps conservatively.

## Authoring checklist

Validate against [`typepack.schema.json`](https://registry.vineyard.run/schemas/typepack.schema.json) in your own repo CI (registry CI checks only the rules in [Publishing — What CI enforces](publishing.md#what-ci-enforces)):

- [ ] Every property sets `type` and explicit `optional` (`"optional": false` for required fields, including `label_property`).
- [ ] `validator` is a structured object; full-value `regex`es are anchored (`^…$`) and avoid lookaround/backreferences.
- [ ] `enum` / `reference` properties include their companion keys.
- [ ] `normalize: crypto_address | hex | url` does not set `case_insensitive: true`; `hostname | ip | cidr` does.
- [ ] `duplicate_key` is a scalar property outside `identity_properties`.
- [ ] No `category.name` collides with another published Type Pack.

## See also

- [Type Pack schema](../reference/typepack-schema.md) · [Distribution, publishing & updates](publishing.md)
- [Reference Type Packs (user guide)](../guide/typepacks.md)
