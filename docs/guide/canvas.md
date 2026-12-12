# The canvas

The canvas is your interactive node/edge workspace. View controls appear on both the **on-canvas toolbar** (top-left) and the **top menu bar** (**Project / Edit / View / Run**), and every command is also searchable in the [command palette](shortcuts.md#command-palette) (**⌘K** / **Ctrl+K**).

## View controls & overlays {#overlays}

| Control | Action | Surfaces |
|---|---|---|
| **Fit view** (**F**) | Frames the entire graph so every node is visible. | Zoom controls, View |
| **Layout** (**L** / **⇧L**) | Applies or re-runs a graph layout. | Toolbar, View |
| **Zoom controls** | Toggles the top-right zoom bar (`-`, `%`/reset to 100%, `+`, **Fit view**). | Toolbar, View |
| **Minimap** | Toggles the bottom-right overview panel. | Toolbar, View |
| **Legend** | Toggles the bottom-left node-type and evidence-grade legend. | Toolbar, View |
| **Grid** / **Snapline** | Toggles the background grid and drag-alignment guides. | Toolbar, View |
| **Filter** | Hides nodes/edges by label, type, evidence grade, or isolated status ([Hiding](#hiding)). | Toolbar |
| **Show all hidden** | Clears all canvas hiding rules. | View |
| **Types**, **Properties**, **Tasks**, **Messages**, **Node table** | Shows or hides workspace panels (**Messages** is omitted in local mode). | View |
| **Reset panel layout** | Restores panels to their default layout (does **not** move graph nodes). | View |
| **Saved views** | Saves and restores node positions, zoom, hiding rules, and panel layout ([Saved views](#saved-views)). | View |

<figure class="vy-shot" markdown="span">
  ![Legend and minimap](../assets/guide/canvas-overlays.webp){ width="800" loading=lazy }
  <figcaption>The legend (bottom-left) lists the types in the graph with counts and the evidence grades; the minimap (bottom-right) marks the current view.</figcaption>
</figure>

### Legend {#legend}

The bottom-left legend lists every node type currently in the graph (click to select all nodes of that type, **Shift**-click to add to selection, hover to dim other types, click the eye icon to hide/show). Below the types, the **Evidence** key lists edge confidence grades with line styles and counts — click a grade to hide or show its edges ([Evidence grades](properties.md#evidence-grades)). Multiple edges between the same pair of nodes automatically curve apart into parallel arcs so each stays clickable.

## Top menu bar

### Project

- **Project settings…** — **General** (owner-editable **Project name** and **Description**, Leave/Delete project), **Access** (project link, organization, view/edit permissions; switching to public while [raw plugin results](properties.md#plugin-raw-results) exist offers **Delete results and publish** or **Publish anyway**), and **People** (invite collaborators by username, set View only / Can edit). Local mode shows **General** only.
- **Export graph (JSON)** / **Import graph (JSON)…** — snapshot export and import ([Export & import](#export-graph-json)).
- **Activity log…** — filterable, exportable audit trail for project members when signed in ([Activity log](#activity-log)).
- **Delete all plugin results…** — clears stored [raw plugin results](properties.md#plugin-raw-results) across the project while keeping visible fields, nodes, and edges.
- **Add from Marketplace…** — installs packs into this project ([Browse & install](installing.md)).

<figure class="vy-shot" markdown="span">
  ![Project settings, Access tab](../assets/guide/project-settings.webp){ width="800" loading=lazy }
  <figcaption>Project settings → Access: the project link, its organization, and who can view, list and edit the project.</figcaption>
</figure>

### Edit & Run

- **Edit** (also on the toolbar): **Select all**, **Select connected / outbound / inbound neighbors (1 hop)** (press repeatedly to walk further hops), **Invert selection**, **Select isolated nodes**, **Clear selection**, **Merge selected nodes…**, **Copy labels** / **Copy labels, defanged**, and **Paste indicators…**. Add new nodes from the **Types** panel or command palette (**Add node: \<type\>**).
- **Run**: **Ask the AI agent…**, **Run plugins…**, **Run the last plugins again on the selection**, and **Skill packs** (installed usable packs, plus project custom packs with **New skill pack** and **Import skill pack…** for owners).

## Right-click menus {#right-click-menus}

- **Node:** Run plugins…, Copy labels (and defanged), Duplicate, Connect to…, Disconnect all (visible edges only), Delete.
- **Edge:** Reverse direction, Delete.
- **Selection:** Run plugins…, Connect to…, Show in node table, Copy labels (and defanged), Merge nodes… (2+ nodes), Delete (N), Select all, Fit view.
- **Empty canvas:** Run plugins… (whole-graph), Select all, Fit view.

<figure class="vy-shot" markdown="span">
  ![Node right-click menu](../assets/guide/canvas-context-menu.webp){ width="301" loading=lazy }
  <figcaption>The node menu.</figcaption>
</figure>

**Delete**, **Delete (N)**, and **Disconnect all** always confirm first (cannot be undone; **Cancel** is focused by default). Deleting a node also removes all connected edges, including hidden ones, whereas **Disconnect all** removes only visible edges. **Esc** closes menus, overlays, and dialogs from front to back before clearing selection.

## Copying labels {#copying-labels}

Select nodes and press **⌘C** (**Ctrl+C**) outside text fields/dialogs (or choose **Copy labels**) to copy full node labels, one per line.

**Copy labels, defanged** neutralizes live IOCs — `hxxps://evil[.]example`, `admin[@]evil[.]example`, `203[.]0[.]113[.]7`, IPv6 `[:]`, nested redirect URLs, and dotted host/filenames (`dc01[.]corp`, `evil[.]exe`) — while leaving hashes, plain numbers, and already-defanged text unchanged. Enable **Settings ▸ Graph ▸ Defang when copying** to make **⌘C** defang by default.

## Pasting indicators {#paste-indicators}

Paste directly onto the canvas (**⌘V** / **Ctrl+V** outside text fields/dialogs), choose **Edit ▸ Paste indicators…**, or click **Paste indicators** on the empty-canvas card to bulk-add IOCs without creating nodes one by one.

The local, zero-token extractor (up to 200,000 chars) detects 15 indicator kinds: IPv4, IPv6, CIDR, domain, URL, email, phone number, MD5, SHA-1, SHA-256, CVE, Bitcoin, Ethereum-format, TRON, and Telegram handles.

- **Automatic refang:** Refangs `hxxp(s)`, bracketed/spaced/escaped dots (`[.]`, `(.)`, `[dot]`, `\.`), and `[@]`/`(at)` during extraction; click **Refang text** to refang the pasted text in place.
- **Strict mapping to installed types:** Existing nodes are badged **In graph** (disabled); mapped indicators start checked (**Ready**, overridable inline); unmapped indicators start unchecked (**Needs type**) with an inline **Select type…** picker grouped by installed Type Pack.
- **Review before adding:** Filter by **All / Ready / Needs type**, then click **Review & add N** to stage them under **Pasted IOCs** in the [Review dialog](running-plugins.md#reviewing-a-runs-changes).

<figure class="vy-shot" markdown="span">
  ![Paste indicators dialog](../assets/guide/paste-indicators.webp){ width="800" loading=lazy }
  <figcaption>Paste indicators: defanged IOCs refanged automatically, duplicates marked In graph, installed types pre-mapped, and unmapped indicators highlighted with an inline type picker.</figcaption>
</figure>

## Layouts

Applying a layout recomputes node positions and fits the view.

<figure class="vy-shot" markdown="span">
  ![View, Layout menu](../assets/guide/canvas-layouts.webp){ width="443" loading=lazy }
  <figcaption>View ▸ Layout, with the active layout checkmarked.</figcaption>
</figure>

| Layout | Best for |
|---|---|
| **ForceAtlas2** *(default)* | General link-analysis exploration; clusters connected entities. |
| **Stress (distance-preserving)** | Representing hop distance faithfully across the canvas. |
| **D3 Force** | Alternative force-directed physics. |
| **Concentric** / **Circular** / **Grid** | Structured, overlap-free arrangements. |
| **Hierarchical (Dagre)** / **Hierarchical (AntV Dagre)** | Directed, layered, or tree-like flows (AntV Dagre is faster on wide graphs). |

## Hiding nodes and edges {#hiding}

Click **Filter** on the toolbar (or use the [Legend](#legend)) to hide visual clutter without altering project data:

- **Label contains…** (or **Show only matches**): case-insensitive label filter (`AS64496` also matches `64496`).
- **Hide nodes with no visible edges**: hides nodes left disconnected after other rules apply.
- **Types** / **Evidence**: untick node types or edge evidence grades to hide them (edges hide automatically when either endpoint is hidden).

Clear rules with **Show all** or **View ▸ Show all hidden**. Hidden items stay in the project (plugins, AI agent, node table, and exports still see them) but cannot be selected on the canvas. Jumping to a hidden node (from the node table, activity log, collaborator presence, or AI `select_node`) reveals it on request until you click **Hide again**; active review previews also override hiding. Rules reset on reload unless saved in a [saved view](#saved-views).

## Panels {#panes}

The workspace arranges **Types** (left), canvas + **Messages** (center; no Messages in local mode), and **Properties** + **Tasks** (right). Drag title bars to rearrange, drag dividers to resize, close any panel with **×**, and restore via **View** (or **Reset panel layout**). Shortcuts (`G T`, `G P`, `G K`, `Enter`/`F2`), starting a plugin run, or agent `select_node` automatically reopen closed panels as needed.

## Saved views {#saved-views}

**View ▸ Saved views** saves the current node positions, zoom/center, [hiding rules](#hiding), and panel layout under a name (saving an existing name replaces it). Opening a view restores that snapshot without moving newly added nodes out of place.

Views are stored **per project and per account on this device** (up to 20 per project, subject to shared browser storage — use **Other projects** in the dialog to free space; never synced or shared with collaborators).

## Node table {#node-table}

<div id="search"></div>

Open **View ▸ Node table** (or **⌘F** / **Ctrl+F**, or **Show in node table** from a selection) to inspect, filter, sort, and bulk-select nodes in a table below the canvas (100 rows/page).

- **Columns & sorting:** **Type**, **Label**, **Fields** (expands to up to 12 per-field columns when filtered to a single type), **Edges** (0 = isolated), **Added**, and **Updated**. Click headers to sort (natural numeric order, empties last); **Shift**-click for secondary sort.
- **Filters & graph search:** Switch **All nodes** / **From selection**, filter by type or canvas visibility (**Shown / Hidden**), or type in **Filter by keyword** (matches type or any property value, case-insensitive). Pressing **⌘F** or **/** from outside the table searches all nodes; **⌘G** / **⇧⌘G** (**Ctrl+G** / **Ctrl+Shift+G**) steps through matches.
- **Selection & navigation:** Checkboxes mirror canvas selection (**Select N on canvas** selects all filtered rows across pages). Use **↓** / **↑** to move rows, **←** / **→** to change pages, **Space** to toggle a row, and **Enter** (or click) to select and center that node (revealing it if hidden). Toggle **Zoom to node** to also zoom in; turn off jump ripple animations under **Settings ▸ General ▸ Motion ▸ Reduce motion** (*This device only*). See [Keyboard shortcuts — Node table](shortcuts.md#node-table) for full table keys.

## Drawing edges {#drawing-edges}

Select one or more source nodes, then **⌘-click** (Mac) or **Ctrl-click** (Windows/Linux) the target node — or press **C** / right-click → **Connect to…** and plain-click the target. Type the free-text relation label and press **Enter** (**Shift**-click or **Reverse** flips direction; **Esc** cancels). One edge exists per ordered `(from, to)` pair; already-connected pairs are skipped.

<figure class="vy-shot">
  <video src="../../assets/guide/draw-edge.mp4" poster="../../assets/guide/draw-edge.webp" width="960" height="638" muted loop playsinline controls preload="none" aria-label="Click one IP, Shift-click another, ⌘-click the AS node, type the relation and press Enter: one edge from each selected node."></video>
  <figcaption>Click one IP, Shift-click another, ⌘-click the AS node, type the relation and press Enter: one edge from each selected node.</figcaption>
</figure>

## Merging nodes {#merging-nodes}

To combine duplicate nodes into one (up to 21 nodes at once), select them and choose **Merge nodes…** (right-click, **Edit → Merge selected nodes…**, or command palette).

- **Keep:** Defaults to the node with the most links (or pick another). Shows how Type Packs relate each node (*same identity*, *same e164*, or *not identified as the same* with a warning).
- **Fields:** Empty fields on the kept node are filled from the others; conflicting fields keep the kept node's value. Two exceptions apply automatically:
    - **`tlp`** always takes the **strictest** label across merged nodes (never lowered).
    - **Source/list fields** (`source_report`, `created_by`, `tags`, `markings`, `references`) are unioned so provenance from all merged nodes is kept.
- **Links:** Links from folded nodes move to the kept node (corroborating matching links and raising TLP if stricter; grades raised by a merge show *Graded by a merge*).
- **Cross-type supersede:** Merging nodes of different types (e.g. replacing a legacy type with a newer one) requires ticking the supersede confirmation box; only links and stricter TLP move over.
- **Staged for review:** Clicking **Review merge** stages a **Merge** change set in the [Review dialog](running-plugins.md#reviewing-a-runs-changes) (blocked if another pending review touches the same nodes). On apply, folded nodes are deleted only after their fields and links land cleanly.

## Export & import graph (JSON) {#export-graph-json}

<div id="import-graph-json"></div>

- **Export (`Project ▸ Export graph (JSON)`):** Downloads a JSON snapshot (`project`, `exported_at`, `nodes`, `edges`). Wait for project load/re-sync to finish before exporting.
- **Import (`Project ▸ Import graph (JSON)…`):** Reads a Vineyard JSON export and creates its nodes and edges fresh (importing twice duplicates nodes; STIX/MISP bundles come in through plugin packs). Rows that violate [data safety rules](properties.md#saving-and-checks) (missing id/type/label, forbidden JS object keys, >200 nesting levels, unsafe numbers, oversized rows, or duplicate/dangling edges) are skipped and summarized by reason.

## Activity log {#activity-log}

Available to signed-in project members via **Project ▸ Activity log…** (not kept in local mode). Shows timestamped (UTC) creations, edits, deletions, and membership changes, with click-to-filter targets and **Show on the canvas** buttons.

| Filter | Matches |
|---|---|
| **Actor** | Exact account username at the time of the write (agent/plugin writes record the analyst who applied them). |
| **Action** | One or more action types (e.g. *Node deleted*, *Edge deleted*). |
| **Target** | Category or a specific node/edge (use the crosshair button to pick the canvas selection). |
| **Period (UTC days)** | Inclusive UTC date range. |

**Export ▸ CSV / JSON** downloads up to 50,000 matching rows (`as of` snapshot, UTC times). Summaries cap at 256 chars and edit rows record overwritten values for up to 20 fields (omitted for view-only members). CSV cells and header lines are formula-escaped for spreadsheets.

## See also

- [The Properties panel](properties.md) · [Running plugins](running-plugins.md) · [Keyboard shortcuts](shortcuts.md)
