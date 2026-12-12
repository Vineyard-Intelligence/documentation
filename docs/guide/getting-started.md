# Getting started

Create your first project, install a **Type Pack** and a **Plugin Pack** from the Marketplace, and run an enrichment on your graph.

## 1. Open the app

Open [app.vineyard.run](https://app.vineyard.run) in your browser or launch the [desktop app](desktop.md). Sign in to land on your dashboard (showing recent projects, collaborator activity, and cross-project entity search), or use the desktop app in [local mode](modes.md) with no account.

## 2. Create a project

Click **New project**, enter a name (and optionally an organization to share it with a team), and click **Create project** to open its canvas.

!!! note "Packs belong to the project"
    Packs are installed onto a **project**, not your account, so all collaborators share the same types and tools. Only the project owner can install, update, or remove packs.

## 3. Meet the workspace

<figure class="vy-shot" markdown="span">
  ![Project workspace](../assets/guide/workspace.webp){ width="800" loading=lazy }
  <figcaption>The project workspace: 1 menu bar, 2 Types, 3 canvas toolbar, 4 zoom controls, 5 minimap, 6 Messages, 7 Properties, 8 Tasks.</figcaption>
</figure>

A brand-new project starts with an onboarding card linking to **Open Marketplace**; once packs are installed, it lets you add nodes manually via **Types**, bulk-extract IOCs with **Paste indicators**, or start with the **AI Agent**. Close or restore any panel via its **×** button or the **View** menu ([The canvas](canvas.md#panes)).

## 4. Install a Type Pack

Open **Project → Add from Marketplace…**, switch to **Type packs**, and install **Infrastructure**. Type Packs define the entity types your nodes use (such as `infrastructure.ip_address` and `infrastructure.domain`) — install them first, or let a Plugin Pack co-install its required Type Packs automatically.

## 5. Install a Plugin Pack

In the Marketplace, install a Plugin Pack — for example **Chaos Reference Pack** (six no-network plugins for practicing on a throwaway graph) or **Domain Recon** (DNS/WHOIS lookups). Review the plain-language **Permissions** list in the approval dialog and click **Install**. See [Browse & install](installing.md).

## 6. Run a plugin & review changes

1. Right-click a node → **Run plugins…** (or press the ▶ toolbar button / **Run ▸ Run plugins…** for whole-graph plugins).
2. Tick the plugins you want, fill any required parameters, and click **Run**.
3. Watch progress in the **Tasks** panel. Plugins never edit the graph directly — when a run stages changes, its badge reads **needs review**.
4. Click the row to open the Review dialog, uncheck anything you do not want, and click **Apply** (or **Discard all**).

<figure class="vy-shot">
  <video src="../../assets/guide/run-plugin.mp4" poster="../../assets/guide/run-plugin.webp" width="1280" height="800" muted loop playsinline controls preload="none" aria-label="Example: right-click example.com, choose Run plugins…, tick DNS Lookup (A Record) and press Run; then click needs review in Tasks and press Apply. Two IP address nodes join the graph."></video>
  <figcaption>Right-click example.com → Run plugins… → tick DNS Lookup (A Record) → Run → click needs review in Tasks → Apply.</figcaption>
</figure>

Runs are ephemeral: only the graph edits you approve with **Apply** reach the project.

## Next steps

- [The canvas](canvas.md) · [The Properties panel](properties.md) · [Running plugins](running-plugins.md)
- [AI agent](ai-agent.md) · [Investigation recipes](recipes/index.md)
