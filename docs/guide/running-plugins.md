# Running plugins

Launch installed plugins from the **Run plugins** panel, monitor them in **Tasks**, and review every staged change before it touches your graph.

## Opening the Run plugins panel {#launch-surfaces}

- **Right-click a node, selection, or empty canvas → Run plugins…**
- **Toolbar ▶ button** or **Run ▸ Run plugins…** in the menu bar.
- **Command palette (**⌘K** / **Ctrl+K**):** Type a plugin name to open the panel with that plugin pre-ticked (nothing runs until you press **Run**).
- **Run again (**Run ▸ Run the last plugins again on the selection**):** Reopens the panel on the current selection with the previous run's plugins and parameters pre-filled (files, lists, and secrets are not retained; resets when you leave the project).

The top scope switch chooses **Selected (N)** (nodes matching each plugin's `consumes`; drop chips with **×** without changing canvas selection) or **Whole graph (N)** (plugins taking no node input). Plugins are grouped into:

- **Matches selection** — plugins whose `consumes` match the selection (with an `N targets` badge).
- **Whole-graph / input via form** — plugins declaring no `consumes` (they still receive your current selection if needed).
- **Not applicable here** — installed, but no matching input types in scope.
- **Desktop only** — cannot run in a browser.

Tick one or more plugins (use the filter box when >6 are installed) and click **Run (N)**.

<figure class="vy-shot" markdown="span">
  ![Run plugins panel](../assets/guide/run-plugins-panel.webp){ width="800" loading=lazy }
  <figcaption>Run plugins opened from a right-click on example.com: the scope switch, the selection chip, and the plugins that match it.</figcaption>
</figure>

## Parameters, settings & API keys {#the-pre-run-form}

Ticking a plugin expands its fields (text, number, switch, dropdown, or file drop zone — caps: 25 MB/file, 50 files, 250 MB/run). Required fields are marked `*` and keep **Run** disabled until filled. For plugins that retain raw API responses, **Keep raw results** selects **Latest** (default) or **Off** ([Plugin raw results](properties.md#plugin-raw-results)).

Plugins needing stored settings (API keys or custom server URLs) show a collapsible **Settings (x/y set)** block:

- **Pack sharing:** Members of the same pack calling the same destinations share one stored key (the field notes which hosts receive it and how many plugins share it).
- **Self-hosted server URLs (`network_configurable`):** The field shows the target host or why an address cannot be used (e.g. `http://` off `localhost` is blocked in browsers). On desktop, local/internal servers need **Trust … on this computer…** to add their origin to **Desktop Settings → Additional trusted origins**.
- **Storage & management:** Keys are stored per account on this device (OS keychain on desktop, tab-session-only in browsers; never sent to Vineyard). Click **Manage Keys & Secrets** (or open **Settings → Keys & Secrets → Plugin keys**) to **Show**, **Set**, **Replace**, **Forget**, or **Forget all…**.

## Reviewing a run's changes {#reviewing-a-runs-changes}

Plugins never edit the graph directly. When a run finishes staging changes, its Tasks row shows a **needs review** badge (runs staging only raw plugin results with zero graph changes write directly without a review dialog; no-op edge edits are skipped).

<figure class="vy-shot" markdown="span">
  ![Review dialog](../assets/guide/review-changes.webp){ width="800" loading=lazy }
  <figcaption>The Review dialog for one run: the staged nodes and edges, the selected row's properties, and Apply (4) / Discard all.</figcaption>
</figure>

- **Inspect & filter:** Click any row to preview its post-apply properties on the right (including **Recorded with this link** for edges, or **Proposed by this change** when reopening history). Press **/** to jump to **Filter by keyword**.
- **Dependencies & deduplication:** Unticking a node automatically excludes edges that depend on it. If an edge references a node from another pending review, apply that review first. Nodes already added to the project since staging merge into the existing node rather than duplicating it.
- **Apply or discard:** Click **Apply (N)** (**⌘Enter** / **Ctrl+Enter**) to commit checked rows, or **Discard all** (with an optional **Why reject?** note passed back to the AI agent). Closing with **×** or **Esc** keeps the review pending along with your checkboxes and note.
- **Partial applies:** Rows that fail to write stay staged with their error reason so you can retry; clicking **Discard all** afterward drops only the remaining rows and keeps what already landed.
- **7-day on-device retention:** Pending reviews (and work staged before a reload, crash, or **Stop**) are kept on this device per account for 7 days and never sent to the server. If a reload interrupts an apply mid-flight, the dialog warns you to check the graph before re-applying or discarding.

## Progress, timeouts & cancellation

- **Stop** in Tasks asks the plugin to unwind (3-second grace period before termination) and **keeps** changes already staged for review.
- **Failures & timeouts** (default 10-minute run budget, max 60 min; 60-second default per-request deadline) discard staged changes. If a run succeeds with zero changes after timed-out requests, a yellow toast lists the unresponsive hosts (*no answer from …*) — read "No changes" there as "could not check".
- Runs launched by the AI agent appear as change sets inside the agent conversation rather than in Tasks ([AI agent](ai-agent.md)).

## See also

- [Tasks & runs](tasks.md) · [AI agent](ai-agent.md) · [The Properties panel](properties.md#plugin-raw-results)
