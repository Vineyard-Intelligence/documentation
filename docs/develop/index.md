# Developer Guide

Extend VINEYARD by authoring a **Plugin Pack**, **Type Pack**, or **Skill Pack** in your own GitHub repository and adding a single metadata pointer to `Vineyard-Intelligence/registry`.

## Architecture & principles

VINEYARD runs plugins and Type Packs **in the user's app** (browser or desktop), never on a server.

```mermaid
flowchart LR
    A["Author repo<br/>GitHub @ commit SHA"] -- "PR: 1 metadata file" --> R["Registry<br/>metadata + digests"]
    R -- "resolve pointer" --> H["App / Host bridge"]
    A -. "fetch via jsDelivr<br/>+ SHA-256 check" .-> H
    H -- "Comlink proxy<br/>(granted scopes only)" --> W["Web Worker sandbox<br/>no DOM, no own network"]
    W -- "ctx.graph writes" --> S["Staging store"]
    S -- "analyst approves" --> G["Project graph"]
    style R fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style H fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

- **Client-side execution:** The server stores pack pointers and serves the graph API; it never executes plugin code or hosts plugin bytes.
- **Metadata-only registry:** Entries point to `repo@<commit-SHA>/path`. Clients fetch packs via jsDelivr and verify SHA-256 digests recorded in `registry/approved-*.json`.
- **Least authority:** Plugin JS runs in a dedicated module Web Worker with no DOM, no site storage, and no direct network. `ctx` exposes only granted [scopes](../reference/scopes.md), and graph writes are staged for analyst review before reaching the project.
- **Ephemeral runs:** Runs live client-side (pending reviews are kept on-device for 7 days); only applied graph changes reach the server.

### Execution flow

1. **Publish:** Push your pack to GitHub and open a PR adding `packs/<identifier>.json` pinned to an immutable commit SHA.
2. **Install & load:** Installing records `{ identifier, url, version }` on the project. Opening the project verifies the pointer against the registry; running a plugin fetches and hashes its bundle before loading.
3. **Sandbox:** The host loads the module into a dedicated Web Worker and passes a [Comlink](https://github.com/GoogleChromeLabs/comlink) `ctx` proxy exposing only declared scopes.
4. **Stage & apply:** Graph reads use the live graph; writes accumulate in a change set until the analyst reviews and clicks **Apply** (except AI-agent runs under **Apply automatically** — see [Sandbox & security](security.md#graph-writes-are-staged-not-applied)).

## The three pack types

| Kind | `content_type` | Identifier | What it is |
|---|---|---|---|
| **Plugin Pack** | `vineyard:pluginpack` | `<ns>.pluginpacks.<name>` | One bundled ESM file exporting one or more `definePlugin({ manifest, run })` entries. |
| **Type Pack** | `vineyard:typepack` | `<ns>.typepacks.<name>` | JSON defining node entity types (properties, validators, icons, normalization). |
| **Skill Pack** | `vineyard:skillpack` | `<ns>.skillpacks.<name>` | JSON investigation playbook read by the AI agent. No code, no permissions. |

Use your own reverse-DNS `<ns>` (at least two labels, e.g. `com.acme`, `io.github.yourname`). `run.vineyard.*` is reserved for first-party packs.

## Prerequisites & runtime scope

- **Plugin Packs:** JS/TS, the single-file SDK ([`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" }), and a bundler producing one ESM file (e.g. esbuild or Vite).
- **Type Packs & Skill Packs:** Plain JSON — no build step.
- **Shipping runtime:** Both browser and desktop run `platforms.web` with `runtime: "sandbox-js"` (desktop adds `web_probe` and CORS waivers; set `platforms.primary: "desktop"` for desktop-only plugins). `platforms.desktop`, `web-proxy`, and `native`/`subprocess` exist in schemas as deferred design and are not read by the host.
