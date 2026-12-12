# Distribution, publishing & updates

Packs live in your GitHub repository; `Vineyard-Intelligence/registry` stores only metadata pointers and SHA-256 digests. Publishing or updating any pack (Plugin, Type, or Skill) is a single-file PR.

## How distribution works {#distribution}

| Path in `Vineyard-Intelligence/registry` | Role |
|---|---|
| `packs/<identifier>.json` | **The only file a PR adds or edits.** One pointer per pack. |
| `registry/community-{plugin,type,skill}packs.json` | **CI-generated** catalog arrays read by the Marketplace — never hand-edit. |
| `registry/approved-{plugin,type,skill}packs.json` | **CI-generated** approved `repo@ref/path` rows with SHA-256 digests (`bundle_sha256` for plugin code). |
| `verified-authors.json` | Operator-managed map of verified namespaces, display handles, and repo owner `github.id`. |

### One self-contained bundle (`platforms.web.entry`) {#one-file}

For Plugin Packs, `platforms.web.entry` must be a repo-relative path inside the pinned commit (e.g. `dist/pack.mjs`, segments `[A-Za-z0-9._-]+`, no `.`/`..`, no URLs or `inline`). Because the host loads the verified bytes into the worker as a `blob:` URL, the module must be **one self-contained ESM file** — no external `import`, no `import.meta.url` asset lookups, no WebAssembly, `eval`, or `new Function`.

### Verification {#verification}

Clients fetch pinned content via `https://cdn.jsdelivr.net/gh/{repo}@{ref}/{path}` on project open (and plugin code on each run). Before loading a document or running a module, the app checks that `repo@ref/path` is in `registry/approved-*.json` and that the fetched bytes match the SHA-256 digest recorded from GitHub (CI verifies GitHub and jsDelivr serve identical bytes). If the registry is unreachable, previously verified packs are checked against digests cached on the device. Released apps run plugin code only from `https://cdn.jsdelivr.net/gh/`.

## Submission workflow

1. **Push and tag** your release in your GitHub repo (`owner/name`), keeping that branch or tag alive — never rewrite its history while listed.
2. **Fork** `Vineyard-Intelligence/registry` and resolve the commit SHA (`python scripts/resolve_ref.py owner/repo <tag>`).
3. **Add `packs/<identifier>.json`** (filename must match `identifier`, pinned to the 40- or 64-hex commit SHA).
4. **Open a PR** — CI runs `.github/workflows/validate.yml` (blocking), followed by human review and merge.
5. Once merged, CI regenerates `registry/*.json` and your pack appears on the next catalog fetch.

## A pack's line and its page {#pack-page}

Every published pack (Plugin Pack, Type Pack, Skill Pack) must declare both fields at pack level:

| Field | Limit | Audience |
|---|---|---|
| `summary` | ≤250 chars, one line | Marketplace cards, pickers, and AI agent lists (must match registry entry verbatim). |
| `description` | ≤16,000 chars, Markdown | Marketplace detail drawer (and agent `list_plugins(pack_id)` on demand; never sent to the agent for Skill Packs). |

The Marketplace renders `description` safely: images are never loaded (URL shown as text), links are non-clickable, and raw HTML is stripped. A lone `vineyard:plugin` cannot carry both fields, so publish even a single plugin as a 1-member `vineyard:pluginpack`.

## What CI enforces {#what-ci-enforces}

All checks are blocking:

- **Entry & authorship:** Filename matches `identifier`; entry validates against its [registry schema](../reference/registry-schema.md); declared `typepacks` and `requires` name live catalog packs (or packs added in the same PR); verified namespaces and author names require `owner.id == github.id` in `verified-authors.json` (`verified` is CI-set).
- **Immutable pin:** `ref` is a 40- or 64-hex commit SHA contained in a branch or tag of `repo` (tags, branches, and fork-only/orphaned commits are rejected).
- **Pinned document match:** `identifier`, `content_type`, `version`, and `summary` match the entry; `summary` (≤250) and `description` (≤16,000) are well formed; Plugin Pack IDs follow `<ns>.pluginpacks.<name>` / `<ns>.plugins.<name>` and never use reserved internal IDs (`run.vineyard.agent`, `.merge`, `.retest`, `.value`).
- **Derived fields:** CI recomputes `scopes_summary`, `platforms`, `services`, `plugin_count`, `desktop_only`, `icon`, `section_count`, and `type_count` and rejects mismatches. (`categories` and `applies_to` are not recomputed — keep them synced yourself.)
- **Plugin bundle & scopes:** `platforms.web.entry` resolves inside the commit, its exported `version`/`license` match the manifest, GitHub and jsDelivr bytes match for SHA-256 hashing, and every `network_configurable` entry references a `type: "url"` config key on the same plugin with valid upper-case `methods` and `https`/`http` `schemes`.
- **Type graph:** Every plugin `io` `typeRef` resolves to a published Type Pack listed in `typepacks`. Type Pack checks: unique `category.name` across the catalog; scalar `identity_properties`; valid `normalize` rules (`case_insensitive: true` only beside `hostname`/`ip`/`cidr`); scalar `duplicate_key` outside identity.

### Human review

Reviewers inspect the bundle for scope proportionality, destructive verbs (`node:delete`/`edge:delete`), `node:read` + `network` exfiltration paths, `network_configurable` data flows, secrets mistakenly placed in `params`, and unshipped desktop runtimes (`native`/`subprocess`). Ship readable (non-minified-only) code for faster review.

## Sample submissions {#sample-submissions}

=== "Plugin Pack (`packs/run.vineyard.pluginpacks.chaos.json`)"

    ```json
    {
      "identifier": "run.vineyard.pluginpacks.chaos",
      "content_type": "vineyard:pluginpack",
      "name": "Chaos Reference Pack",
      "author": "VINEYARD",
      "summary": "Six graph-manipulation plugins for demos and validation.",
      "repo": "Vineyard-Intelligence/pluginpack-chaos",
      "ref": "024c36cf17011abb4a7fc6004ced208751c13473",
      "path": "plugins/chaos-pack.manifest.json",
      "version": "1.0.3",
      "platforms": ["web"],
      "scopes_summary": { "network": false, "graph_write": true, "secret_config": false },
      "plugin_count": 6,
      "icon": "boxes",
      "typepacks": []
    }
    ```

=== "Type Pack (`packs/run.vineyard.typepacks.infrastructure.json`)"

    ```json
    {
      "identifier": "run.vineyard.typepacks.infrastructure",
      "content_type": "vineyard:typepack",
      "name": "Infrastructure",
      "author": "VINEYARD",
      "summary": "Network-infrastructure and web OSINT entities and their relationships.",
      "repo": "Vineyard-Intelligence/typepack-basic",
      "ref": "721e3fdab2bdcace019cd9329b47b1014d8acdbb",
      "path": "typepacks/infrastructure.json",
      "version": "4.0.0",
      "categories": ["infrastructure", "web"],
      "type_count": 15,
      "icon": "network"
    }
    ```

For a Skill Pack entry example, see [Skill Packs](skillpacks.md#publishing-to-the-registry).

## Updates {#updates}

All three pack kinds update the same way: edit `packs/<identifier>.json` in place with the new commit `ref` and a **higher SemVer `version`**.

- Projects store `{ identifier, url, version }` and compare installed `version` against the catalog's `version` as SemVer (re-pinning `ref` without raising `version` is never offered as an update; `latest_url` is ignored).
- Clicking **Update** opens the approval dialog, marking added permissions **New** and co-installing any new required dependencies under **Also installs** (updates are refused if any dependency is missing or withdrawn).
- Project-local custom Skill Packs are stored on the project and never receive registry updates.

## Taking a pack down {#taking-a-pack-down}

Never delete a live pack's row (existing projects would keep loading it silently). Add a `status` block instead:

```json
"status": {
  "state": "deprecated",
  "reason": "Unmaintained since the upstream API shut down.",
  "since": "2026-08-09",
  "replacement": "com.acme.pluginpacks.recon"
}
```

| State | In the Marketplace | In projects that installed it |
|---|---|---|
| `deprecated` | Browsable and installable, badged (still pin-verified) | Loads normally; shows `reason` once per project open |
| `withdrawn` | Hidden from browse; installs and updates refused (operator-only) | **Refused on load**; shows `reason` instead |

Update or delist any dependent packs (`requires`/`typepacks`) in the same PR before delisting. Delete a row outright only for a mistaken or duplicate entry nobody installed.

## See also

- [Registry entry schemas](../reference/registry-schema.md) · [Scopes reference](../reference/scopes.md) · [Marketplace](../marketplace.md)
