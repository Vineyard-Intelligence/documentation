# Working with Skill Packs

A Skill Pack is a text **investigation playbook** the AI agent reads on demand. It runs no code and requests no permissions — it guides *how* the agent investigates.

## Structure & installation

Each Skill Pack contains an **`overview`** (router read first), **`sections`** (loaded one at a time on demand), and **`starters`** (ready-made prompt templates with `{{variable}}` blanks), plus `applies_to` and `triggers` hints.

Install Skill Packs from the [Marketplace](../marketplace.md) like any pack. Required Plugin Packs (`requires`) are co-installed automatically.

!!! note "Dependency gating"
    A Skill Pack is offered only while **every** required Plugin Pack is installed **and runnable on the current platform**. For example, **Account & identity pivoting** requires WhatsMyName (desktop-only), so it is hidden in browsers.

Current Marketplace Skill Packs:

| Skill Pack | Targets | Requires | Purpose |
|---|---|---|---|
| **Account & identity pivoting** | `identity.handle`, `account`, `email_address`, `person` | WhatsMyName (desktop only) | Pivot from one handle/email to other accounts and corroborate identity. |
| **Infrastructure pivoting** | `infrastructure.ip_address`, `domain`, `certificate`, `autonomous_system` | None (uses installed DNS/RDAP/cert/ASN plugins) | Expand an indicator into its connected infrastructure one verifiable hop at a time. |

## Using a Skill Pack

Open **Run ▸ Skill packs** and pick a pack to view its **Overview**, **sections**, and categorized **starters** (with a filter box at the top; press **Esc** to close the panel).

<figure class="vy-shot" markdown="span">
  ![Skill pack panel](../assets/guide/skillpack-panel.webp){ width="800" loading=lazy }
  <figcaption>The Skill pack panel: overview, sections and starters on the left; the chosen starter, its blanks and the prompt preview on the right.</figcaption>
</figure>

- **Launch from a starter:** Pick a starter, fill the blanks, optionally set **Work without stopping to confirm** and **Answer language** (remembered per device), and click **Ask the agent to follow this**. The prompt is placed into a new AI conversation for you to review or edit before sending.
- **Or just ask naturally:** The agent checks `applies_to` / `triggers` and loads relevant skills on its own. If a step needs an uninstalled plugin, the agent says so instead of guessing.

## Your project's own skill packs {#custom-skill-packs}

Project owners can maintain custom skill packs stored directly in the project (badged **Custom** in **Run ▸ Skill packs**):

| Action | Where | What it does |
|---|---|---|
| **Make a copy** | Skill pack panel | Saves an editable project copy (`local.project.skillpacks.*`, unaffected by registry updates). |
| **New skill pack** | **Run ▸ Skill packs** | Creates a blank pack in the editor. |
| **Import skill pack…** | **Run ▸ Skill packs** | Loads a `.skill.json` file (≤1 MB) into the editor; offers **Replace it** or **Import as a copy** on ID conflicts, and re-keys reserved `run.vineyard` / `VINEYARD` names. |
| **Edit / Export JSON / Delete** | Skill pack panel (custom packs) | Edit in-app, download as `.skill.json`, or delete for all project members. |

- **Editor validation:** The bottom bar counts blocking *problems* and non-blocking *warnings* (nothing saves until you click **Save**; concurrent edits prompt **Reload pack**). In local mode, fill **Author** manually before saving or exporting.
- **Permissions & limits:** Editors can view, run, and export custom packs (viewers cannot); only the project owner can create, edit, or delete them. Up to **32 custom packs** per project (≤256 KB each; ≤1 MB total when signed in).
- **Safety & missing plugins:** Custom packs are never reviewed by the registry (the agent is told so, and app safety rules still outrank them). Custom packs whose required plugins cannot run stay dimmed (*needs plugins*) so you can still edit or export them.

## See also

- [AI agent](ai-agent.md) · [Browse & install](installing.md) · [Authoring Skill Packs](../develop/skillpacks.md)
