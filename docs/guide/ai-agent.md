# AI agent

The **AI agent** runs client-side in your session: model calls go directly from the app to your chosen AI provider, and conversations, plans, session scopes, and project memory stay on your device per account (never sent to the Vineyard server).

## The AI agent panel {#the-ai-agent-panel}

Open the floating panel from **Run ▸ Ask the AI agent…**, the toolbar, or **G** then **A** (drag the header to move, double-click to maximize, drag edges to resize).

- **Session switcher:** Search past chats (**Search chats…**), start a **New** chat, **Rename** inline, or **Pin** conversations (running chats show a pulsing dot).
- **Setup drawer** (3 tabs):
    - **Session scope** (this conversation only): **Rules**, **Already allowed**, **Hosts nothing may collect from** (including subdomains; enforced on plugins, search, fetch, and commands), and **Tools ruled out**.
    - **Project memory:** Persistent notes shared across all conversations in the project.
    - **Settings:** Provider, model, API key, **model capability badges** (**Tools**, **Reasoning**, **Image**, **PDF**, **JSON Schema**, context size — click **Probe / edit inputs** to test or override vision/PDF), optional **Fast-vs-Strong routing** (**Utility model** for planner/compaction/repair/skeptic and **Parallel worker model**), and **Advanced** overrides (**Temperature**, **Max output tokens**, **Context window**, **Seed**).
- **⋯ menu:** **Export this conversation as HTML** (standalone page with **Save as JSON**), **Open the agent's working folder** (desktop only), and **Delete conversation…**.

<figure class="vy-shot" markdown="span">
  ![AI agent panel with Setup open](../assets/guide/ai-setup.webp){ width="800" loading=lazy }
  <figcaption>The AI agent panel with Setup open on Session scope. The chips above the message box show the apply mode, commands, follow-up turns, reasoning effort and context usage.</figcaption>
</figure>

### Status chips

Chips above the message box override account defaults for this conversation (choose **Follow my settings** to reset; **Follow-up** applies to the next message only):

- **Apply mode:** **Review everything**, **Review everything (AI-assisted)** (default; unticks discouraged rows), or **Apply automatically** (amber chip), plus **Stop and ask before anything is removed or overwritten** and **Have an independent check test each inference** (adds a **Check** column and **Independent check** pane in Review).
- **Commands** *(desktop only)*: **Do not run commands**, **Ask every time**, **Ask only for risky commands**, or **Never ask** (red chip).
- **Follow-up:** **Keep working after this turn, on its own** for up to N turns (requires **Apply automatically**).
- **Effort:** Per-conversation reasoning effort (**Provider default**, or **Off** through **Max**; dimmed on non-reasoning models).
- **Context occupancy (`<pct>% · <limit>`):** Click to run manual [compaction](#conversation-compaction-token-compression).

<figure class="vy-shot" markdown="span">
  ![Apply chip menu](../assets/guide/ai-apply-menu.webp){ width="292" loading=lazy }
  <figcaption>The first chip's menu, here set to Apply automatically with the independent check on.</figcaption>
</figure>

### Composing, attachments, steering & navigation {#composing-attachments-steering}

- **Slash commands & `@` mentions:** Type `/` for `/compact`, `/scope`, `/export`, `/new`, or `/skill <name>`, and `@` to mention graph nodes. Press **↑** in an empty box to recall your last prompt.
- **Multimodal attachments:** Attach up to **4 files/message** via the paperclip button, drag-and-drop, or paste (`⌘V` / `Ctrl+V`): images (`PNG`, `JPEG`, `WebP`, `GIF`, ≤5 MiB) and `PDF`s (≤5 MiB) checked against model capability badges, plus text/log/IOC files (`.txt`, `.log`, `.csv`, `.json`, `.eml`, `.yara`, `.stix`, etc., ≤200 KiB, inlined as untrusted data for any model). Stored locally in IndexedDB with the chat.
- **Mid-turn steering:** While a turn runs (and no review is blocking), type in **Steer the running turn…** to queue corrections injected before the agent's next step.
- **Interactive questions (`ask_analyst`):** Pauses the turn with an inline banner (or modal if running in the background) offering clickable choices and free-text reply.
- **Turn jump rail & Mermaid diagrams:** Chats with 3+ turns show a left-edge jump rail with hover previews. Fenced ```` ```mermaid ```` blocks toggle between code and interactive zoom/pan diagrams (**Open larger view** for modal viewer).
- **Plan strip & folded tool calls:** Multi-tool turns fold into one expandable summary line naming any Skill Packs loaded. External image URLs in replies are never auto-loaded.

<figure class="vy-shot" markdown="span">
  ![AI agent panel during a run](../assets/guide/ai-agent-panel.webp){ width="800" loading=lazy }
  <figcaption>A run in progress: the Plan strip on top, an automatic follow-up turn, and 18 tool calls folded into one line that names the skill pack the agent read.</figcaption>
</figure>

### Investigation flow {#investigation-flow}

Click **View investigation flow graph** in the **Plan** strip header to open a live DAG of the conversation — **Seed**, **Steer**, **Goal** (with verdict), **Lead** (priority, state, tool/worker counts), and **Evidence** cards linked by **Derives / After / Pivots / Produces / Proves**.

- Active leads pulse while running; Evidence cards carry staging fate badges (**APPLIED**, **PENDING**, **DISCARDED**, etc.) and Skeptic verdicts, filterable via **Hide rejected**, **Active only**, and **Retired**.
- Click any node to highlight its lineage and open the inspector (**Open Review** or **Locate on canvas** / double-click). Opening the modal with a canvas node/edge selected auto-centers the matching card.

## Closing and deleting a conversation {#closing-and-deleting-a-conversation}

- **Closing** (**×** or **Esc**) never stops an active turn; reopen it anytime from **Tasks** or the session switcher.
- **Deleting** (**⋯ → Delete conversation…**) confirms first, stops any running turn and its plugins, discards unapplied change sets (keeping already-applied graph edits), and removes the conversation, scope, and plan from this device.

## What the agent can do {#what-the-agent-can-do}

All graph writes follow your apply mode, and every turn is bounded by the **Step budget** (parallel workers and `challenge_claim` share a separate allowance of 5× the step budget).

| Capability | Tools | Guardrails & notes |
|---|---|---|
| **Inspect & query graph** | `list_node_types`, `graph_stats`, `read_nodes`, `find_nodes`, `get_node`, `read_edges`, `node_neighbors`, `similar_hashes`, `get_selection`, `filter_nodes` | Read-only over the live graph (edges include evidence grades and `corroborated_by`; agent cannot set grades). `filter_nodes` runs regexes safely in a background worker. |
| **Analyze structure & patterns** | `find_paths`, `neighborhood`, `common_ground`, `aggregate_values`, `graph_structure`, `rank_nodes` | Read-only. Skips >50-edge shared-infrastructure hubs by default (reporting what was skipped) and applies installed Type Pack normalization rules. |
| **Extract indicators** | `extract_indicators` | Local extraction of 15 IOC kinds (incl. defanged forms, checksum-verified wallets, and installed-type mapping). Stages nothing on its own. |
| **Find & merge duplicates** | `find_duplicates`, `merge_nodes` | Groups duplicates by Type Pack rules and stages merges (up to 20 folded into 1). See [Duplicates and merging](#duplicates-and-merging). |
| **Edit graph** | `create_node`, `update_node`, `delete_node`, `create_edge`, `update_edge`, `delete_edge`, `read_staged`, `drop_staged` | Governed by apply mode, destructive/overwrite hold, and independent check. |
| **Run installed plugins** | `list_plugins`, `invoke_plugin` | Runs installed plugins (including against `staged_*` nodes created earlier in the same turn) and stages results as separate change sets. Enforces ruled-out hosts and digest checks. |
| **Web search & page reading** | `web_search`, `fetch_page` | Controlled by [Web search & page reading](#web-search-and-page-reading); enforces ruled-out hosts and sends `no-referrer`. |
| **Plan, ask & parallelize** | `update_plan`, `prove_goal`, `ask_analyst`, `investigate_in_parallel`, `read_findings`, `challenge_claim` | Up to 5 parallel workers (8 steps each; no nested fan-out or merges); up to 8 `challenge_claim` checks per turn. |
| **Memory, skills & view** | `remember`, `consolidate_memory`, `list_skills`, `load_skill`, `select_node` | Memory capped by **Project memory size**; skills require runnable plugins; `select_node` focuses up to 200 nodes/edges on the canvas (view-only). |
| **Shell commands** *(desktop)* | `run_command` | Controlled by **Commands** chip/setting; runs in the project working folder (2 min default, 10 min max); single-line only (invisible/bidi characters refused); enforces ruled-out hosts. |
| **Workspace files** *(desktop)* | `list_files`, `read_file`, `write_file`, `edit_file`, `delete_file` | Restricted to the project working folder (overwrites back up; deletes move to `.vineyard-trash/`). Refuses Windows shortcut/shell extensions (`.url`, `.lnk`, `.scf`, `.library-ms`, `.searchConnector-ms`, `desktop.ini`). |

### Duplicates and merging {#duplicates-and-merging}

`find_duplicates` groups nodes with the same Type Pack identity or `duplicate_key` (e.g. phone `e164`), and `merge_nodes` stages the exact same merge flow as the canvas ([Merging nodes](canvas.md#merging-nodes) — fills empty fields, raises `tlp`, unions source/list fields, moves/corroborates links, and skips any duplicate modified since staging). Parallel workers report duplicates to the lead agent rather than merging directly. Under **Apply automatically**, merges pause for review whenever **Stop and ask before anything is removed or overwritten** is on or the independent check refutes the merge.

## Web search and page reading {#web-search-and-page-reading}

Configured under **Settings → AI agent** (takes effect on the next message). Turn off **Allow web search** to remove both `web_search` and `fetch_page` from the agent and its workers.

### Search providers

Queries are generated from your project and sent to the selected provider (keys and SearXNG URLs are **This device only**, never sent to Vineyard):

| Provider | Route | Key | Availability |
|---|---|---|---|
| **Serper / Brave (via Vineyard server)** *(Serper default)* | `auxiliary.vineyard.run` → Serper / Brave | None | Signed in (web & desktop); falls back to **DuckDuckGo** in local mode |
| **Serper / Mojeek / Exa / DeepSeek (own key)** | App → provider | Required | Web & desktop |
| **Brave / Kimi (own key)** | Desktop app → provider | Required | Desktop only (falls back to server Serper on web) |
| **SearXNG (self-hosted)** | App → your instance (`formats: [json]` + CORS) | None | Web & desktop |
| **Jina** | App → Jina | Optional (rate-limited without key) | Web & desktop |
| **DuckDuckGo** | Desktop app → DuckDuckGo | None | Desktop only (*unreliable* on VPN/datacenter IPs) |

### Page reading modes

| Mode | Behavior |
|---|---|
| **Whichever works** *(default)* | Desktop fetches directly first (falling back to `r.jina.ai`); web sends to `r.jina.ai` first (falling back to direct fetch). Converts HTML to Markdown. |
| **Reader service (r.jina.ai)** | Always fetches via `r.jina.ai` (sees every opened URL; follows redirects remotely). |
| **Direct, converted to Markdown** | Fetches directly with no third party (web requires CORS; desktop refuses loopback/private networks and checks redirects against ruled-out hosts). |
| **Direct, exactly as served** | Same direct fetch without HTML conversion (for JSON/plain text; uses more context on HTML). |

Under **Desktop app**, **Allow non-standard ports** (off by default) lets direct desktop fetches reach ports other than 80/443 while keeping loopback and private networks blocked.

## AI agent settings {#ai-agent-settings}

Open **Settings → AI agent** (**⌘,** / **Ctrl+,**) for account-wide defaults (stored locally in local mode; keys and chat history stay **This device only** and are managed under **Settings → Keys & Secrets**).

- **Behaviour:** **Planning before a turn** (*Automatic* / *Every turn* / *Off*), **Reasoning effort** (mechanical utility calls cap at *Low*), **Step budget** (default 50, 1–200), **Project memory size** (default 50 notes, 10–200), **Compaction threshold** (default 70%, 30–75%), **Allow web search**, **Show reasoning**, **Show token usage**, and **Re-arrange the graph after each turn**.
- **Desktop app:** Default **Run commands on this machine** policy and **Allow non-standard ports**.
- **Generation & Prompts:** Default **Temperature**, **Top-p**, **Max output tokens**, **Seed** (overridden per device by **Setup → Settings → Advanced**), plus customizable **System prompt** (≤40,000 chars) and **Independent review prompt** (≤20,000 chars) with **Reset to default**.

### Review and apply {#review-and-apply}

Default apply mode (**Review everything** / **AI-assisted** / **Apply automatically**), **Stop and ask before anything is removed or overwritten** (default on), **Have an independent check test each inference** (default off), and **Verification limit** (default 50, 1–500).

## Conversation compaction {#conversation-compaction-token-compression}

Long chats compact automatically when estimated input reaches your **Compaction threshold** (default 70% of the model's context window, or 64,000 tokens if unknown) — or manually via `/compact` or clicking the **context occupancy** chip.

- The **most recent 4 turns** always stay verbatim.
- Older turns are summarized (≤200 words of indicators, evidence, decisions, and open questions) using your **Utility model** (or main model, capped at **Low** effort); binary attachments are replaced with text stubs (`[attached: name (kind)]`).
- Your visible transcript and exports stay intact, and if summarization fails, history is left unchanged.

## See also

- [Working with Skill Packs](skillpacks.md) · [Tasks & runs](tasks.md) · [Running plugins](running-plugins.md)
