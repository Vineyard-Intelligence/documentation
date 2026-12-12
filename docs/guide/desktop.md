# The desktop app

The VINEYARD desktop app (macOS, Windows, Linux) wraps the same app as [app.vineyard.run](https://app.vineyard.run) and adds [local mode](modes.md), OS keychain encryption for keys, desktop-only plugins (`web_probe` and CORS waivers), and AI agent command/file tools.

## Two settings windows {#settings-and-desktop-settings}

- **Settings** (**⌘,** / **Ctrl+,**, or sidebar **Settings**): The in-app settings shared with the web app — account, AI agent, keys, appearance, and developer options. Works even while typing in a text field on desktop.
- **Desktop Settings** (**Vineyard → Desktop Settings…** `⌥⌘,` on macOS; **File → Desktop Settings…** on Windows/Linux): Desktop-wrapper settings — **Backend** server URL, **Additional trusted origins** (for local/internal servers needing CORS waivers), **Updates**, and **Key storage**.

## Notable menu behaviors {#menus}

- **Edit:** When the canvas has focus, **Select All**, **Copy** ([Copying labels](canvas.md#copying-labels)), and **Paste** ([Paste indicators](canvas.md#paste-indicators)) act on the graph (the canvas has no undo).
- **View:** Toggles project panels (**Types**, **Properties**, **Tasks**, **Messages**, **Node table** — **Messages** is omitted in local mode) and zooms the entire window (separate from graph zoom).
- **Help:** **Keyboard Shortcuts** (**⌘/** / **Ctrl+/**), **Documentation**, **Release Notes**, and **Troubleshooting → Reload / Force Reload** (no shortcut is bound to Reload so stray **⌘R**/**Ctrl+R** presses cannot interrupt active runs).
- **Window closing:** On Windows and Linux, **Ctrl+W** is intentionally unbound so it does not accidentally quit the single-window app (use **Window → Close** or **Alt+F4**).

## See also

- [Keyboard shortcuts — In the desktop app](shortcuts.md#desktop-app) · [Signed in or local](modes.md) · [AI agent](ai-agent.md)
