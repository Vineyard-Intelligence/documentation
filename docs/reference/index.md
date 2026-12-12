# Reference

Field-by-field contracts for VINEYARD's pack manifests, registry entries, and permission scopes. For conceptual guidance and walkthroughs, see the [Developer Guide](../develop/index.md).

## Pages

| Page | Covers |
|---|---|
| [Plugin manifest schema](plugin-schema.md) | `vineyard:plugin` manifest fields (`identifier`, `platforms`, `io`, `params`, `scopes`, `lifecycle`). |
| [Type Pack schema](typepack-schema.md) | `vineyard:typepack` entity types, properties, normalization rules, and validators. |
| [Registry entry schemas](registry-schema.md) | Catalog rows for `community-pluginpacks.json`, `community-typepacks.json`, and `community-skillpacks.json`. |
| [Scopes reference](scopes.md) | `manifest.scopes` keys, `graph` verbs, and the `ctx` members each scope unlocks. |

## Canonical JSON-Schemas

The authoritative schemas live in `Vineyard-Intelligence/registry` under `schemas/`. If prose and schema ever disagree, the schema wins. Registry CI validates registry entries against their schemas; pack documents are not schema-validated by CI or the app (run them in your own CI).

| File | Schema for |
|---|---|
| [`schemas/plugin.schema.json`](https://registry.vineyard.run/schemas/plugin.schema.json) | `vineyard:plugin` manifest |
| [`schemas/pluginpack.schema.json`](https://registry.vineyard.run/schemas/pluginpack.schema.json) | `vineyard:pluginpack` manifest (schema is the reference) |
| [`schemas/typepack.schema.json`](https://registry.vineyard.run/schemas/typepack.schema.json) | `vineyard:typepack` document |
| [`schemas/registry-plugin-entry.schema.json`](https://registry.vineyard.run/schemas/registry-plugin-entry.schema.json) | `community-pluginpacks.json` row |
| [`schemas/registry-typepack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-typepack-entry.schema.json) | `community-typepacks.json` row |
| [`schemas/registry-skillpack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-skillpack-entry.schema.json) | `community-skillpacks.json` row |

Skill Pack documents have no JSON Schema; see [Skill Packs](../develop/skillpacks.md#the-document).

## Naming conventions

- **Identifiers:** reverse-DNS under your namespace — `<ns>.(plugins|pluginpacks|typepacks|skillpacks).<name>` (`run.vineyard` is reserved for first-party packs).
- **Discriminators (`content_type`):** `vineyard:plugin`, `vineyard:pluginpack`, `vineyard:typepack`, or `vineyard:skillpack`.
- **Versions:** SemVer strings everywhere.
- **Entity types:** qualified `category.name` (e.g. `infrastructure.ip_address`).
