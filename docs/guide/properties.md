# The Properties panel

The **Properties** panel (top-right, above Tasks) displays the current canvas selection: one node, one edge, or a multi-node count with **Show in node table**. It stays live as collaborators, plugins, or the AI agent update the project.

## View only {#view-only}

When viewing a project without edit permission (public link or read-only collaborator), the panel shows *View only*: values remain readable, searchable, and copyable, **+ Field** / **Remove field…** / JSON **Edit** are disabled, and **Re-verify** stays available (applying still requires edit access). Local mode is always editable.

## A node {#a-node}

The header shows the node's icon, label, **ID**, qualified **Type** (`infrastructure.domain`), recent writer in this session, and a view switcher (**Table**, **Document**, **JSON** — remembered per device).

### The grid & filtering {#the-grid}

In **Table** view, declared Type Pack fields appear first (`*` marks required fields), followed by undeclared fields under **Added fields**. Each row shows a value-kind marker (`—` empty, `T` text, `#` number, switch boolean, `{}` object, `[]` list). Hover names for descriptions and values for full previews; drag the column divider to resize.

Above the grid, **Find a field or value** filters by name or value (case-insensitive, persisted across node selections; `AS64496` matches `64496`) and **Hide empty** hides blank non-required fields (*This device only*).

## Reading & editing values {#reading-values}

<div id="editing-a-value"></div>

Values are formatted by what they contain (without altering stored data). Click the chevron (**›**) on rich values to expand an inline detail view; click any value (or press **Tab**, or **Enter**/**F2** on the canvas) to edit.

| Value kind | Display & inline detail (**›**) | Editing |
|---|---|---|
| **Text / long text** | First line + `+N lines`; **›** shows full text with **Find** and **Copy**. | One-line input (**Enter** saves) or multi-line (**⌘Enter** / **Ctrl+Enter** saves). |
| **Code / raw record** | Monospace first line; **›** adds line numbers, YARA/Sigma/PGP/WHOIS highlighting, **Find**, **Wrap**, **Copy**, **Download**, **Edit**. | Code editor (**Save** button). |
| **URL / Email / IP / CIDR / Hash** | Highlights host/domain, `v4`/`v6` special ranges, or shortened hash + algorithm; **›** breaks down components, **Defanged** toggle, and lists other matching nodes in the project. | Live format/checksum feedback while typing. |
| **Crypto address** | Chain + checksum badge (EIP-55, Base58Check, Bech32/m); **›** shows format/network and a confirmed block-explorer link when the chain is unambiguous. | Live checksum feedback. |
| **Date / Datetime / Enum / Boolean / Color** | `datetime` shows UTC + relative time; `boolean` distinguishes unset (`—`) from `false`; unlisted enum values show `(not in type)`. | Date picker, searchable choice list, switch, or hex color picker (saves immediately). |
| **Lists (`array` or list-text)** | Chips + count; **›** lists one entry per row with per-item menus and **Edit as text**. | Type + **Enter** to add chips, **×** to remove (homogeneous lists keep their type; edit mixed/empty numeric lists in **JSON**). |
| **JSON (`object` / nested list)** | Single-line preview; **›** opens a foldable **Tree** with **Find**, click-to-copy paths, and **Raw**. | Click **{ }** to open the JSON editor (**Save** validates and writes; **Cancel**/**Esc** discards). |

In text, number, date, and code fields, **Esc** reverts to the stored value; leaving a field saves automatically.

## Saving, checks & concurrent edits {#saving-and-checks}

- **Type validation:** Edits are checked against the node's Type Pack (type, enum, `validator.regex`, `min`/`max`) before saving — only changed fields are checked, and undeclared **Added fields** are unchecked. Invalid values stay in the field with the reason so you can fix or revert them.
- **Data safety limits:** All writers (UI, plugins, AI agent, JSON import) enforce: max **256 KB** per node (1 MB JSON editor input), max **200 nesting levels**, integers within safe/64-bit bounds (quote large IDs as strings so JavaScript does not round past `2^53`), and no `__proto__`, `constructor`, or `prototype` keys in newly written JSON.
- **Concurrent edits:** Incoming changes from collaborators or plugins appear live without overwriting a field you are actively typing in. Saving writes only the fields you changed (the **JSON** editor asks before overwriting a field changed by someone else).

## The value menu {#the-value-menu}

Hover any value (or list entry inside **›**) and click **⋯**:

- **Copy**, **Copy defanged** (neutralizes URLs, hosts, emails, IPs — see [Copying labels](canvas.md#copying-labels)), and **Copy refanged** (when stored defanged).
- **Search the graph** — opens the [Node table](canvas.md#search) filtered to the refanged value.
- **Indicator actions** (for IP/CIDR, domain, URL, email, phone, file hash, CVE, or BTC/TRON/EVM address — excluding the node's own identity or cert/fingerprint hashes): **Go to …** (and **Select it and run plugins…**) if already in the graph, **Review the staged …** if pending review, or **New … node…** to stage the node plus a link labelled with the field name.
- **Open in browser…** — for `http(s)://` URLs (confirms first and shows Unicode for punycode look-alikes).
- **Remove field…** — on undeclared fields (with confirmation).

## Adding and removing fields {#adding-and-removing-fields}

Click **+ Field** below the grid to add an undeclared field immediately (not staged):

- Names must follow snake_case (`^[a-z][a-z0-9_]*$`, ≤31 chars) and cannot collide with declared/existing fields or `constructor`/`prototype`. **Suggested** offers `notes`, `tags`, and common custom fields from other nodes of the same type.
- Choose **Text**, **Number**, **Boolean**, **Array**, or **Object** (non-empty value required; **⌘Enter** / **Ctrl+Enter** adds from anywhere in the form).
- Remove undeclared fields via **⋯ → Remove field…** (declared fields stay in the grid; clear their value or delete optional ones in **JSON** view).

## Plugin raw results {#plugin-raw-results}

Plugins calling `ctx.retain` or `ctx.retainExcerpt` store only the **latest successful (HTTP 2xx, non-binary) response per call name** in a hidden, read-only `__plugin_results` slot (never storing request URLs, request headers, or response headers other than `content_type`).

- **Table → Plugin raw results** (below **+ Field**, hidden when empty) groups calls by plugin with sizes and metadata (call name, time, plugin version, HTTP status, `excerpt` / `truncated` badges). Clicking a row fetches the payload on demand into a searchable JSON tree (**Find**, click keys to copy paths or values to copy).
- Expand a row's **⋯** menu for **Copy JSON**, **Save JSON**, or **Delete this result** (each plugin group also offers **Delete all results of \<plugin\>**, and **Project ▸ Delete all plugin results…** clears the whole project).
- **Public projects:** Anyone who can view a public project can read stored raw results; switching a project with raw results to public prompts **Delete results and publish** or **Publish anyway**. Toggle per-plugin retention (**Latest** / **Off**) in [Run plugins](running-plugins.md#the-pre-run-form).

## Document and JSON views {#document-and-json-views}

- **Document:** Displays the node as one readable page — identity, scalar fields, long text/code blocks, *Not collected* fields, **Source** timestamps (click **Who created and changed it** to query the activity log when signed in), **Edges** grouped by label/grade (clickable), and **Copy as Markdown** (escapes all data values as code in UTC).
- **JSON:** Shows visible data as **Raw** indented JSON or a searchable **Tree** (**Find** filters to matching keys/values and ancestors; click keys for paths). Click **Copy JSON** or **Edit** to change, add, or remove fields in bulk (asks before removing fields or overwriting concurrent edits; if selection changes with unsaved edits, offers **Copy your JSON**).

## An edge {#a-link}

Clicking an edge shows its `from → to` endpoints, **ID**, label writer (*Edited here*, *Written by the assistant*, *Written by \<plugin\>*), **Evidence** grade and grader, editable **relation** (≤1,024 chars, non-empty) and **confidence** (**asserted** or **unassessed** for manual grading), plus **Recorded with this link** (read-only metadata stored by the writer, including `corroborated_by`).

### Evidence grades {#evidence-grades}

Every edge carries one confidence grade, drawn with its own canvas line style (strongest first):

| Grade | Line style | Meaning | Comes from |
|---|---|---|---|
| `assessed` | Solid | Tested by an independent check and held. | Independent check or applied **Re-verify** |
| `asserted` | Long dashes | Vouched for by a human analyst (not an automated check). | Manual edge creation or manual grading |
| `recorded` | Medium dashes | Directly observed by a tool, quoted by an endpoint's own fields, or corroborated by 2+ distinct collectors. | Plugin/agent runs, value-menu links, or multi-collector corroboration |
| `circumstantial` | Short dashes | Consistent with evidence, but innocent explanations also fit. | Independent check or **Re-verify** |
| `contested` | Heavy amber | Refuted by the check, kept manually by an analyst. | Independent check or **Re-verify** |
| `unassessed` | Dotted | No automated check or direct observation recorded. | Shared-attribute links, unchecked AI inferences, or manual reset |

**How grades are assigned without a model:**

- Direct collector discovery (e.g. DNS Lookup `resolves to`, crt.sh `subdomain`), endpoint-quoting-endpoint fields (e.g. `profile_url` matching target), or a second distinct collector confirming the same wording → **`recorded`** (adds the second collector to `corroborated_by`; re-running the same plugin or agent agreement does not corroborate).
- Shared-attribute links between existing nodes (e.g. shared registrar/nameserver) or unchecked AI inferences → **`unassessed`**.
- Edges you draw yourself → **`asserted`**.

Grades reflect what was known when set and never stop you from editing or building on a link.

### Re-verify {#re-verify}

Click **Re-verify** on an edge to ask the independent check (using your [AI agent](ai-agent.md) model key) to re-evaluate the link against current graph context. The verdict is staged in a **Re-verification** review set: *still valid* → `assessed`, *inconclusive* → `circumstantial`, *stale* → `contested` (never deletes the edge; *not checked* never lowers the grade). Use the dropdown arrow (**Re-collect with the agent**) to draft a fresh collection prompt in a new AI conversation.

## See also

- [The canvas](canvas.md) · [Running plugins](running-plugins.md) · [AI agent](ai-agent.md#review-and-apply)
