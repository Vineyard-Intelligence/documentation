# Keyboard shortcuts

Press **?** or **⌘/** (**Ctrl+/**) outside text fields — or click **Keyboard shortcuts** at the bottom of the sidebar — to open the searchable in-app shortcut list.

## Command palette {#command-palette}

Press **⌘K** (**Ctrl+K**) anywhere, even inside a text field, to search and run:

- Menu bar, toolbar, and right-click commands (including **Filter the canvas…**, **Show all hidden**, **Save view…**).
- **Settings** sections, **Layouts**, and **Saved views** on this device.
- **Add node: \<type\>**, runnable plugins (opens **Run plugins** pre-ticked; nothing runs until you press **Run**), **Run the last plugins again**, and Skill Pack starters.
- **Nodes** by any property value (selects and centers the node).

With an empty query, the palette lists your 8 most recently used commands. Destructive actions (**Delete**, **Disconnect all**, **Stop the AI agent's turn**) always ask for confirmation first.

## How shortcuts behave

- **Canvas focus:** Canvas keys act only when the canvas has focus (click it or press **G** then **C**, shown by a thin blue outline). Keys pressed inside Properties or other panels never delete or mutate the graph.
- **Layered `Esc`:** Each press closes the frontmost overlay, menu, dropdown, or dialog first, and finally clears the selection.
- **Clipboard on canvas:** Outside text fields and dialogs, **⌘C** (**Ctrl+C**) copies selected node labels and **⌘V** (**Ctrl+V**) opens [Paste indicators](canvas.md#paste-indicators) when detectable indicators are on the clipboard.
- **Korean & non-US layouts:** Letter shortcuts work by physical key position under Korean IME (so the key for ㄹ triggers **F**), and IME-switch keys are ignored. Symbol shortcuts (`[`, `]`) follow the character typed.
- **Disabling single-key shortcuts:** Toggle **Settings → General → Keyboard → Single-key shortcuts** (*This device only*) to turn off bare-letter and `G`-chord keys while keeping **Esc**, **Enter**, arrows, **Delete**, and **⌘/Ctrl** shortcuts. Menus and tooltips automatically reflect your setting.

## All shortcuts

The list is generated from the same table as the list in the app, and names each action as the app
does.

<!-- shortcuts:start -->
<!-- Generated from lib/keymap.ts in the frontend repository by `npm run docs:shortcuts`. Change the keymap, not this list. -->

### Everywhere

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Close what is in front<br><small>One thing per press: a menu, a waiting Connect to…, the panel in front, and last the selection.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Open settings<br><small>A Mac browser may keep this key for its own settings; Settings is also in the sidebar.</small> | <kbd>⌘</kbd><kbd>,</kbd> | <kbd>Ctrl</kbd>+<kbd>,</kbd> |
| Search the graph<br><small>Into the node table’s keyword filter, over every node: the table opens if it is closed, or drops its other filters, keeping what is typed. In a text field the key is the browser’s own find.</small> | <kbd>⌘</kbd><kbd>F</kbd> / <kbd>/</kbd> | <kbd>Ctrl</kbd>+<kbd>F</kbd> / <kbd>/</kbd> |
| Next search result<br><small>The next row the node table’s keyword filter finds, selected and centered on the canvas.</small> | <kbd>⌘</kbd><kbd>G</kbd> | <kbd>Ctrl</kbd>+<kbd>G</kbd> |
| Previous search result<br><small>The previous row the node table’s keyword filter finds, selected and centered on the canvas.</small> | <kbd>⇧</kbd><kbd>⌘</kbd><kbd>G</kbd> | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> |
| Show keyboard shortcuts<br><small>Not while you are typing in a field.</small> | <kbd>?</kbd> / <kbd>⌘</kbd><kbd>/</kbd> | <kbd>?</kbd> / <kbd>Ctrl</kbd>+<kbd>/</kbd> |
| Open the command palette<br><small>A menu, toolbar or right-click command, a setting, a plugin or a node, by name.</small> | <kbd>⌘</kbd><kbd>K</kbd> | <kbd>Ctrl</kbd>+<kbd>K</kbd> |
| Go to the AI agent | <kbd>G</kbd> then <kbd>A</kbd> | <kbd>G</kbd> then <kbd>A</kbd> |
| Go to the canvas | <kbd>G</kbd> then <kbd>C</kbd> | <kbd>G</kbd> then <kbd>C</kbd> |
| Go to Properties | <kbd>G</kbd> then <kbd>P</kbd> | <kbd>G</kbd> then <kbd>P</kbd> |
| Go to Types | <kbd>G</kbd> then <kbd>T</kbd> | <kbd>G</kbd> then <kbd>T</kbd> |
| Go to Tasks | <kbd>G</kbd> then <kbd>K</kbd> | <kbd>G</kbd> then <kbd>K</kbd> |
| Project settings… | <kbd>G</kbd> then <kbd>S</kbd> | <kbd>G</kbd> then <kbd>S</kbd> |
| Add from Marketplace… | <kbd>G</kbd> then <kbd>M</kbd> | <kbd>G</kbd> then <kbd>M</kbd> |

### Command palette

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Move through the commands | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Run the highlighted command<br><small>One that cannot be undone asks first, or opens the question its menu item opens.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Close the palette<br><small>While it asks before a command, Esc goes back to the list.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Canvas

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Fit view | <kbd>F</kbd> | <kbd>F</kbd> |
| Fit the selection to the view | <kbd>⇧</kbd><kbd>F</kbd> | <kbd>Shift</kbd>+<kbd>F</kbd> |
| Zoom in | <kbd>=</kbd> / <kbd>+</kbd> | <kbd>=</kbd> / <kbd>+</kbd> |
| Zoom out | <kbd>-</kbd> | <kbd>-</kbd> |
| Zoom to 100% | <kbd>0</kbd> | <kbd>0</kbd> |
| Pan left | <kbd>←</kbd> / <kbd>⇧</kbd><kbd>←</kbd> | <kbd>←</kbd> / <kbd>Shift</kbd>+<kbd>←</kbd> |
| Pan right | <kbd>→</kbd> / <kbd>⇧</kbd><kbd>→</kbd> | <kbd>→</kbd> / <kbd>Shift</kbd>+<kbd>→</kbd> |
| Pan up | <kbd>↑</kbd> / <kbd>⇧</kbd><kbd>↑</kbd> | <kbd>↑</kbd> / <kbd>Shift</kbd>+<kbd>↑</kbd> |
| Pan down | <kbd>↓</kbd> / <kbd>⇧</kbd><kbd>↓</kbd> | <kbd>↓</kbd> / <kbd>Shift</kbd>+<kbd>↓</kbd> |
| Choose a layout | <kbd>L</kbd> | <kbd>L</kbd> |
| Lay the graph out again | <kbd>⇧</kbd><kbd>L</kbd> | <kbd>Shift</kbd>+<kbd>L</kbd> |
| Select all | <kbd>⌘</kbd><kbd>A</kbd> | <kbd>Ctrl</kbd>+<kbd>A</kbd> |
| Select connected neighbors (1 hop) | <kbd>N</kbd> | <kbd>N</kbd> |
| Select inbound 1-hop nodes | <kbd>[</kbd> | <kbd>[</kbd> |
| Select outbound 1-hop nodes | <kbd>]</kbd> | <kbd>]</kbd> |
| Run plugins… | <kbd>R</kbd> | <kbd>R</kbd> |
| Ask the AI agent about the selection | <kbd>A</kbd> | <kbd>A</kbd> |
| Connect to… | <kbd>C</kbd> | <kbd>C</kbd> |
| Edit the selection’s value | <kbd>↵</kbd> / <kbd>F2</kbd> | <kbd>Enter</kbd> / <kbd>F2</kbd> |
| Delete | <kbd>⌫</kbd> / <kbd>⌦</kbd> | <kbd>Delete</kbd> / <kbd>Backspace</kbd> |
| Copy labels<br><small>Of the selected nodes, one per line, while no text is selected and you are not typing in a field.</small> | <kbd>⌘</kbd><kbd>C</kbd> | <kbd>Ctrl</kbd>+<kbd>C</kbd> |
| Add a node to the selection | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |
| Select the nodes in an area | <kbd>⇧</kbd>-drag | <kbd>Shift</kbd>-drag |
| Add every node of a type to the selection<br><small>On a row of the legend; a plain click selects only that type.</small> | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |

### Connecting nodes

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Connect the selected nodes to the node you click | <kbd>⌘</kbd>-click | <kbd>Ctrl</kbd>-click |
| Connect the other way, from the node you click to the selection | <kbd>⇧</kbd><kbd>⌘</kbd>-click | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>-click |
| After Connect to…, connect the other way | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |
| Create the edges, named as you typed | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Stop connecting<br><small>While Connect to… waits for its target, or in the box that names the edge.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Review

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Filter the changes by keyword | <kbd>/</kbd> | <kbd>/</kbd> |
| Apply the checked changes | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Move to the next or previous change | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Turn to the next or previous page | <kbd>→</kbd> / <kbd>←</kbd> | <kbd>→</kbd> / <kbd>←</kbd> |
| Tick or untick the change in focus | <kbd>Space</kbd> | <kbd>Space</kbd> |
| Close, keeping what you ticked and wrote<br><small>In the keyword filter while it holds text, the first Esc empties it.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### AI agent

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Bring back your last question | <kbd>↑</kbd> | <kbd>↑</kbd> |
| Send your message | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Start a new line | <kbd>⇧</kbd><kbd>↵</kbd> | <kbd>Shift</kbd>+<kbd>Enter</kbd> |
| Close the Setup drawer, then the panel<br><small>A running turn goes on.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Save the memory note you are editing | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Stop editing the note | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Close the new lead without adding it<br><small>In the plan’s Add a lead box.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Team chat

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Complete the highlighted / command<br><small>Tab completes it too. A command already typed out in full is sent instead.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Move through the / commands | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Hide the / command list | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Properties

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Save a one-line value | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Save long text or code | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Put the value back as stored | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Node table

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Filter the node table by keyword<br><small>Pressed in the table: its scope and other filters stay as they are.</small> | <kbd>/</kbd> | <kbd>/</kbd> |
| Move to the next or previous row<br><small>From anywhere in the table but a field or a choice, across pages; in the keyword filter too, with something typed.</small> | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Turn to the next or previous page of rows | <kbd>→</kbd> / <kbd>←</kbd> | <kbd>→</kbd> / <kbd>←</kbd> |
| Tick or untick the row you are on | <kbd>Space</kbd> | <kbd>Space</kbd> |
| Select only the row’s node and center it<br><small>As a click on the row does, from anywhere in the table but a field or a choice, or from the keyword filter with something typed; a node the canvas hides is shown.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Add a row to the selection, or take it out | <kbd>⌘</kbd>-click | <kbd>Ctrl</kbd>-click |
| Add the rows from the last one you clicked | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |
| Sort by another column as well<br><small>On a column header, after the first column.</small> | <kbd>⇧</kbd>-click | <kbd>Shift</kbd>-click |
| Empty the keyword filter | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Resizable panes

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Put a resized pane back to its default height<br><small>With the bar between two panes focused: the AI agent’s plan, the Review dialog’s independent check. A double-click does it too.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Move the bar up or down | <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> |
| Make the pane its smallest or largest | <kbd>↖</kbd> / <kbd>↘</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> |

### Skill packs

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Save the skill pack you are editing | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |

### Settings

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Save the key or secret you are editing<br><small>In Keys &amp; Secrets.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Stop editing it, keeping what was stored | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Projects

| Action | Mac | Windows and Linux |
| --- | --- | --- |
| Close the search results<br><small>In Search entities across your projects.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

<!-- shortcuts:end -->

## In the desktop app {#desktop-app}

Additional keys provided by the desktop app's native menus ([The desktop app](desktop.md#menus)):

| Mac | Windows, Linux | Action |
|---|---|---|
| ⌥⌘, | — | Open Desktop Settings (Windows/Linux: **File → Desktop Settings…**). |
| ⌘0, ⌘+, ⌘- | Ctrl+0, Ctrl++, Ctrl+- | Window zoom: actual size, in, out. |
| ⌃⌘F | F11 | Toggle full screen. |
| ⌘W | — | Close window on Mac (keeps app running; on Windows/Linux **Ctrl+W** is intentionally unbound). |
| ⌘Q | Ctrl+Q (Linux), Alt+F4 (Windows) | Quit. |

On desktop, **⌘,** (**Ctrl+,**) and **⌘/** (**Ctrl+/**) work even while typing in a field, and **Reload** has no shortcut so stray keystrokes cannot interrupt active runs.

## See also

- [The canvas](canvas.md) · [The desktop app](desktop.md) · [AI agent](ai-agent.md)
