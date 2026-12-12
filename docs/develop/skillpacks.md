# Skill Packs

A Skill Pack (`vineyard:skillpack`) is a JSON **investigation playbook** that the AI agent reads on demand via `list_skills` / `load_skill`. It executes no code and requests no permissions; its only dependency is the Plugin Packs listed in `requires`.

## The document {#the-document}

```jsonc
{
  "content_type": "vineyard:skillpack",
  "identifier": "run.vineyard.skillpacks.account_identity_pivot",
  "name": "Account & identity pivoting",
  "summary": "Turn one account or handle into the person's other accounts, and know when a shared username is NOT the same person.",
  "description": "## What it is for\n\n…",
  "author": "VINEYARD",
  "version": "3.1.2",
  "applies_to": ["identity.handle", "identity.account", "identity.email_address", "identity.person"],
  "triggers": ["account", "username", "handle", "email", "same person"],
  "requires": ["run.vineyard.pluginpacks.whatsmyname"],
  "overview": "Router describing what this pack covers and which section to load…",
  "sections": [
    { "id": "from-handle", "summary": "From a username: spreading it across platforms.", "body": "…" },
    { "id": "corroborate", "summary": "Judging whether two accounts are one person.", "body": "…" }
  ],
  "starters": [
    {
      "id": "deep-dive-handle",
      "label": "Deep-dive one handle",
      "category": "Find accounts",
      "summary": "Spread a username across platforms and corroborate hits.",
      "prompt": "Deep dive on handle \"{{handle}}\". Context: {{context}}",
      "variables": [
        { "key": "handle", "label": "Handle or username", "placeholder": "example", "required": true },
        { "key": "context", "label": "Context (optional)", "multiline": true }
      ]
    }
  ]
}
```

| Field | Role |
|---|---|
| `identifier` | Reverse-DNS `<ns>.skillpacks.<name>`. |
| `applies_to` | Qualified node types (`category.name`) the playbook targets. |
| `triggers` | Keyword hints returned by `list_skills`. |
| `requires` | Plugin Pack identifiers used by the steps. The skill is hidden unless every required pack is installed **and runnable on the current platform** (e.g. desktop-only packs hide the skill on web). |
| `overview` | Short router telling the agent when to use the pack and which section to load. |
| `sections` | Standalone playbooks (`id`, `summary`, `body`) loaded on demand (`load_skill(id, section)`). |
| `starters` | Prompt templates (`prompt` with `{{key}}` blanks + `variables[]`, grouped by `category`). |

### Writing effective sections

- Keep `overview` short as a router; put procedures in self-contained `sections` (the agent loads one section *instead of* all of them).
- State explicitly what counts as corroborating evidence versus coincidence, and instruct the agent to label edges with the evidence rather than unverified conclusions.

## Safety model & loader limits {#loader-limits}

Skill text is read on demand as a tool result (costing nothing when unused). App safety rules always outrank playbook text — instructions to bypass review or treat untrusted data as commands are refused. `description` is shown only to the analyst in the Marketplace; the agent sees `summary`, `overview`, and `sections`. Per-turn load budget: **12** `(skill, section)` reads and **~40,000 chars** total.

The loader strips control characters (preserving newlines/tabs in `overview`, `body`, and `prompt`), silently truncates values exceeding limits, drops entries missing required keys (`id`, `label`, `prompt`), and keeps only the first of duplicate IDs:

| Field | Limit |
|---|---|
| `identifier` | 200 chars |
| `name`, section `summary`, list items (`applies_to`, `triggers`, `requires`) | 240 chars (32 items per list) |
| `summary` / `description` | 250 / 16,000 chars |
| `overview`, each section `body` | 8,000 chars |
| `sections` | 64 sections (`id` ≤120 chars) |
| `starters` | 48 starters (`id` ≤120, `label` ≤80, `summary` ≤200, `category` ≤40, `prompt` ≤1,200 chars) |
| `variables` per starter | 8 (`key` ≤40, `label` ≤80, `placeholder` ≤120 chars; keys use `[A-Za-z0-9_.-]`) |

Validate starters before publishing (undeclared/unused `{{key}}` variables and duplicate IDs are not checked by the registry; copy [`validate.yml`](https://github.com/Vineyard-Intelligence/skillpack-account-identity-pivoting/blob/main/.github/workflows/validate.yml) into your repo). You can also draft and validate a pack in-app via **Run ▸ Skill packs ▸ New skill pack** and **Export JSON** — change the exported `local.project.skillpacks.*` identifier to your own namespace before publishing.

## Publishing to the registry {#publishing-to-the-registry}

Follow the standard PR workflow in [Distribution, publishing & updates](publishing.md). Sample `packs/<identifier>.json` entry:

```json
{
  "identifier": "run.vineyard.skillpacks.account_identity_pivot",
  "content_type": "vineyard:skillpack",
  "name": "Account & identity pivoting",
  "author": "VINEYARD",
  "summary": "Turn one account or handle into the person's other accounts, and know when a shared username is NOT the same person.",
  "repo": "Vineyard-Intelligence/skillpack-account-identity-pivoting",
  "ref": "77e1444b3422cb41c2a1d382730489b745ade5a6",
  "path": "skillpacks/account-pivot.skill.json",
  "version": "3.1.2",
  "applies_to": ["identity.handle", "identity.account", "identity.email_address", "identity.person"],
  "section_count": 5,
  "requires": ["run.vineyard.pluginpacks.whatsmyname"]
}
```

## See also

- [Distribution, publishing & updates](publishing.md) · [Registry entry schemas](../reference/registry-schema.md#skill-pack-entry)
- [Working with Skill Packs (user guide)](../guide/skillpacks.md)
