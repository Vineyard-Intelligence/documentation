# Signed in or local

VINEYARD runs either **signed in** to a server (web or desktop) or in **local mode** (desktop app only), where projects live as `<id>.vineyard.json` files in a folder on your computer with no account. In both modes, plugins execute locally, AI model calls go straight to your provider, and installed packs are verified against the registry on project open.

## What differs

| Area | Signed in (web or desktop) | Local mode (desktop only) |
|---|---|---|
| **Storage & sync** | Stored on the Vineyard server; synced across devices. Settings sync with your account unless marked **This device only**. | One `<id>.vineyard.json` file per project in your chosen folder (max 256 MB/file). No sync or cloud backup — back up the folder yourself and keep filenames unchanged. |
| **Collaboration & sharing** | Project links, Public/Private access, username invitations, Organizations, collaborator presence indicators, **Messages** chat, and **Activity log**. | Single-user only: no links, collaborators, Organizations, Messages pane, or Activity log (always editable). |
| **Dashboard** | **Continue**, **Since your last visit**, **Activity**, cross-project entity search, invitations, and top-bar announcements. | **Continue** only. |
| **Desktop capabilities** | Desktop app only: desktop-only plugins, AI shell commands/file tools, and all AI/search providers. (Web greys out desktop-only features.) | All desktop capabilities available. |
| **Vineyard services** | Packs calling Vineyard-operated services (`Vineyard service` chip, e.g. Telegram) authenticate via your session. | Blocked (`Account required` chip); all other packs install and run normally. |
| **Web search & page reading** | Default search uses **Serper** (or **Brave**) via the Vineyard server. Desktop fetches pages directly; web uses `r.jina.ai` first. | Server search options are disabled (falls back to **DuckDuckGo** by default). Page reading fetches directly ([AI agent — Web search](ai-agent.md#web-search-and-page-reading)). |
| **Keys & secrets** | Stored per account on this device (OS keychain on desktop; tab-only on web), never sent to the server. | Stored in local mode's own keychain slot, isolated from signed-in accounts. |

## Switching modes

### To local mode

1. In the desktop app, go to the **Sign in** screen (click **Log out** in the avatar menu if signed in).
2. Choose **Work locally, without an account** and pick or create a folder.
3. Click **Restart now** (or **Later** to switch on next launch).

### Back to a server

Click **Connect to a server** at the bottom of the sidebar or under **Settings → About → Storage**. The app restarts and reconnects to the server configured in **Desktop Settings… → Backend**.

### What happens to your data

- **Nothing is moved or deleted.** Server projects stay on the server; local `.vineyard.json` files stay in their folder. To copy a graph across modes, use **Project ▸ Export graph (JSON)** and **Import graph (JSON)…** (re-install packs and export/import [custom skill packs](skillpacks.md#custom-skill-packs) separately).
- **Strict file validation:** Externally modified or corrupt `.vineyard.json` files are refused rather than silently repaired, with an error naming the invalid row or limit. If a local save fails, the in-app edit is rolled back so UI and disk stay in sync.
- **Per-mode isolation:** AI conversations, project memory, keys, and settings are kept separately for local mode and each signed-in account. Choosing **Work locally** asks for a folder each time — pick the same folder to reopen your projects.

## See also

- [The desktop app](desktop.md) · [Getting started](getting-started.md) · [AI agent](ai-agent.md)
