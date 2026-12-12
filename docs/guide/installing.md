# Browse & install

The Marketplace is a static catalog fetched from `registry.vineyard.run` — search, filtering, and sorting run locally in your browser with no server query or telemetry.

## Browsing the Marketplace

- **[Marketplace page](../marketplace.md) on this site:** Public, read-only catalog browser (no account needed).
- **In-app Marketplace** (**Project → Add from Marketplace…**): Install, update, and remove packs directly (requires project owner permissions; browse-only outside a project).

<figure class="vy-shot" markdown="span">
  ![Marketplace inside a project](../assets/guide/marketplace.webp){ width="800" loading=lazy }
  <figcaption>The marketplace opened from a project: the kind toggle, the Installed / Updates available switch, and Install on every card.</figcaption>
</figure>

Filter by search query (name, author, description, identifier, categories/types), pack kind (**All / Plugin packs / Type packs / Skill packs**), **Verified only**, and in-project status (**All / Installed / Updates available**).

### Reading a card & detail drawer

Each card shows *author · kind · count · version* (with a verified `✓` when set by the registry) plus chips indicating requirements:

- **Plugin Packs:** `Desktop only` / `Some desktop only`, `API key`, `Vineyard service` (`Account required` in local mode).
- **Skill Packs:** `Needs N plugins`.
- **Type Packs:** No chips.

<figure class="vy-shot" markdown="span">
  ![Marketplace card](../assets/guide/marketplace-card.webp){ width="434" loading=lazy }
  <figcaption>A Plugin Pack card: the meta line (author · kind · count · version) under the name, and a Some desktop only chip.</figcaption>
</figure>

Click a card to open the **detail drawer**, which lists every included plugin, its input/output types, repository link, and a plain-language **Permissions** summary.

<figure class="vy-shot" markdown="span">
  ![Marketplace detail drawer](../assets/guide/marketplace-drawer.webp){ width="657" loading=lazy }
  <figcaption>The detail drawer lists each plugin with the types it takes and adds, and what it is allowed to do.</figcaption>
</figure>

!!! note "What verified `✓` means"
    Verified `✓` attests to the *author's identity* (set by the registry), not a guarantee of safety or quality. Always review permissions before installing.

## Installing packs

Packs belong to the **project** (so all collaborators share them) and are fetched from the author's repo at the pinned commit whenever the project opens. Only the project owner can change installed packs.

1. Click **Install** on a card to open the **approval dialog**, review its permissions and co-installed dependencies, and confirm.
2. **Automatic dependency co-install:** Installing a Plugin Pack automatically adds required Type Packs; installing a Skill Pack pulls in required Plugin Packs and their Type Packs (already-installed packs are skipped).
3. **Batch install:** Tick multiple cards from verified authors (or click **Select all verified**) and choose **Install N selected**. Unverified packs (or verified packs with unverified dependencies) always go through individual approval dialogs.

<figure class="vy-shot" markdown="span">
  ![Install approval dialog](../assets/guide/install-approval.webp){ width="565" loading=lazy }
  <figcaption>The approval dialog for Domain Recon: one line per permission, with the reason the pack gives under each network permission.</figcaption>
</figure>

## Updating and removing packs

Installs stay pinned until you update them. When a newer SemVer version appears in the catalog, cards show **Update** and the toolbar offers **Update all**:

- **Batch updates (`Update all`):** Splits updates into **Update together** (verified authors, no new permissions, no removed types) and **Review separately** (unverified author/dependency, new permissions, removed/dropped types, missing/withdrawn dependencies — each with a **Review** button for its individual approval dialog).
- **Approval & breaking warnings:** Individual updates mark added permissions **New** and new dependencies under **Also installs**. If a Type Pack update removes types still used by nodes or plugins (or a Plugin Pack stops consuming an existing node type), the dialog lists affected counts and changes the button to **Update anyway** (existing nodes are left unconverted).
- **Uninstalling:** Open the pack and click **Installed — click to remove** (warns with node counts if a Type Pack's types are still in use).
- **Retired packs:** Badged **Deprecated** (installable with a notice) or **Withdrawn** (cannot be installed; shown only in projects that already have it so you can remove it).

## See also

- [Running plugins](running-plugins.md) · [Working with Type Packs](typepacks.md) · [Working with Skill Packs](skillpacks.md)
