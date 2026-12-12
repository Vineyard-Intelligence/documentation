# 단축키

입력칸 밖에서 **?** 또는 **⌘/**(**Ctrl+/**)를 누르거나 사이드바 하단의 **Keyboard shortcuts**를 클릭하면 검색 가능한 단축키 목록이 열립니다.

## 커맨드 팔레트 {#command-palette}

입력칸 안에서도 **⌘K**(**Ctrl+K**)를 눌러 다음을 검색하고 실행할 수 있습니다.

- 메뉴 바·툴바·우클릭 명령(**Filter the canvas…**, **Show all hidden**, **Save view…** 포함).
- **Settings** 섹션, **Layouts**, 기기에 저장된 **Saved views**.
- **Add node: \<타입\>**, 실행 가능한 플러그인(**Run plugins**가 해당 플러그인 체크 상태로 열리며 **Run**을 누르기 전에는 실행되지 않음), **Run the last plugins again**, Skill Pack 스타터.
- 모든 속성 값으로 **노드** 검색(선택 및 중앙 이동).

검색어가 비어 있으면 최근 실행한 명령 8개가 먼저 표시됩니다. 되돌릴 수 없는 작업(**Delete**, **Disconnect all**, **Stop the AI agent's turn**)은 항상 확인을 거칩니다.

## 단축키 동작 방식 {#how-shortcuts-behave}

- **캔버스 포커스:** 캔버스 단축키는 캔버스에 포커스가 있을 때만 동작합니다(캔버스 클릭 또는 **G** 다음 **C**, 얇은 파란 테두리 표시). Properties나 다른 패널에서 누른 키는 그래프를 변경하지 않습니다.
- **단계적 `Esc`:** 누를 때마다 가장 앞의 오버레이·메뉴·드롭다운·대화 상자부터 하나씩 닫고, 마지막에 선택을 해제합니다.
- **캔버스 클립보드:** 입력칸과 대화 상자 밖에서 **⌘C**(**Ctrl+C**)는 선택 노드 라벨을 복사하고, **⌘V**(**Ctrl+V**)는 감지 가능한 지표가 있을 때 [지표 붙여넣기](canvas.md#paste-indicators)를 엽니다.
- **한글 및 다국어 자판:** 한글 입력기에서도 물리적 키 위치로 단축키가 동작하며(ㄹ 키 → **F**), 한/영·한자·Shift+Space 등 입력 전환 키는 무시됩니다. 기호 키(`[`, `]`)는 실제 입력되는 문자를 따릅니다.
- **단일 키 끄기:** **Settings → General → Keyboard → Single-key shortcuts**(*This device only*)를 끄면 단일 문자 키와 `G` 조합 키만 꺼지고 **Esc**, **Enter**, 화살표, **Delete**, **⌘/Ctrl** 조합은 유지됩니다. 메뉴와 툴팁에도 즉시 반영됩니다.

## 전체 단축키

아래 목록은 앱 안의 목록과 같은 표에서 생성되며, 각 동작을 앱에 표시되는 영어 이름으로 적습니다.

<!-- shortcuts:start -->
<!-- Generated from lib/keymap.ts in the frontend repository by `npm run docs:shortcuts`. Change the keymap, not this list. -->

### Everywhere

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Close what is in front<br><small>One thing per press: a menu, a waiting Connect to…, the panel in front, and last the selection.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Open settings<br><small>A Mac browser may keep this key for its own settings; Settings is also in the sidebar.</small> | <kbd>⌘</kbd><kbd>,</kbd> | <kbd>Ctrl</kbd>+<kbd>,</kbd> |
| Search the graph<br><small>Into the node table’s keyword filter, over every node: the table opens if it is closed, or drops its other filters, keeping what is typed. In a text field the key is the browser’s own find.</small> | <kbd>⌘</kbd><kbd>F</kbd> / <kbd>/</kbd> | <kbd>Ctrl</kbd>+<kbd>F</kbd> / <kbd>/</kbd> |
| Next search result<br><small>The next row the node table’s keyword filter finds, selected and centered on the canvas.</small> | <kbd>⌘</kbd><kbd>G</kbd> | <kbd>Ctrl</kbd>+<kbd>G</kbd> |
| Previous search result<br><small>The previous row the node table’s keyword filter finds, selected and centered on the canvas.</small> | <kbd>⇧</kbd><kbd>⌘</kbd><kbd>G</kbd> | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd> |
| Show keyboard shortcuts<br><small>Not while you are typing in a field.</small> | <kbd>?</kbd> / <kbd>⌘</kbd><kbd>/</kbd> | <kbd>?</kbd> / <kbd>Ctrl</kbd>+<kbd>/</kbd> |
| Open the command palette<br><small>A menu, toolbar or right-click command, a setting, a plugin or a node, by name.</small> | <kbd>⌘</kbd><kbd>K</kbd> | <kbd>Ctrl</kbd>+<kbd>K</kbd> |
| Go to the AI agent | <kbd>G</kbd> 다음 <kbd>A</kbd> | <kbd>G</kbd> 다음 <kbd>A</kbd> |
| Go to the canvas | <kbd>G</kbd> 다음 <kbd>C</kbd> | <kbd>G</kbd> 다음 <kbd>C</kbd> |
| Go to Properties | <kbd>G</kbd> 다음 <kbd>P</kbd> | <kbd>G</kbd> 다음 <kbd>P</kbd> |
| Go to Types | <kbd>G</kbd> 다음 <kbd>T</kbd> | <kbd>G</kbd> 다음 <kbd>T</kbd> |
| Go to Tasks | <kbd>G</kbd> 다음 <kbd>K</kbd> | <kbd>G</kbd> 다음 <kbd>K</kbd> |
| Project settings… | <kbd>G</kbd> 다음 <kbd>S</kbd> | <kbd>G</kbd> 다음 <kbd>S</kbd> |
| Add from Marketplace… | <kbd>G</kbd> 다음 <kbd>M</kbd> | <kbd>G</kbd> 다음 <kbd>M</kbd> |

### Command palette

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Move through the commands | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Run the highlighted command<br><small>One that cannot be undone asks first, or opens the question its menu item opens.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Close the palette<br><small>While it asks before a command, Esc goes back to the list.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Canvas

| 동작 | Mac | Windows·Linux |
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
| Add a node to the selection | <kbd>⇧</kbd>-클릭 | <kbd>Shift</kbd>-클릭 |
| Select the nodes in an area | <kbd>⇧</kbd>-드래그 | <kbd>Shift</kbd>-드래그 |
| Add every node of a type to the selection<br><small>On a row of the legend; a plain click selects only that type.</small> | <kbd>⇧</kbd>-클릭 | <kbd>Shift</kbd>-클릭 |

### Connecting nodes

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Connect the selected nodes to the node you click | <kbd>⌘</kbd>-클릭 | <kbd>Ctrl</kbd>-클릭 |
| Connect the other way, from the node you click to the selection | <kbd>⇧</kbd><kbd>⌘</kbd>-클릭 | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>-클릭 |
| After Connect to…, connect the other way | <kbd>⇧</kbd>-클릭 | <kbd>Shift</kbd>-클릭 |
| Create the edges, named as you typed | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Stop connecting<br><small>While Connect to… waits for its target, or in the box that names the edge.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Review

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Filter the changes by keyword | <kbd>/</kbd> | <kbd>/</kbd> |
| Apply the checked changes | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Move to the next or previous change | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Turn to the next or previous page | <kbd>→</kbd> / <kbd>←</kbd> | <kbd>→</kbd> / <kbd>←</kbd> |
| Tick or untick the change in focus | <kbd>Space</kbd> | <kbd>Space</kbd> |
| Close, keeping what you ticked and wrote<br><small>In the keyword filter while it holds text, the first Esc empties it.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### AI agent

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Bring back your last question | <kbd>↑</kbd> | <kbd>↑</kbd> |
| Send your message | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Start a new line | <kbd>⇧</kbd><kbd>↵</kbd> | <kbd>Shift</kbd>+<kbd>Enter</kbd> |
| Close the Setup drawer, then the panel<br><small>A running turn goes on.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Save the memory note you are editing | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Stop editing the note | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Close the new lead without adding it<br><small>In the plan’s Add a lead box.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Team chat

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Complete the highlighted / command<br><small>Tab completes it too. A command already typed out in full is sent instead.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Move through the / commands | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Hide the / command list | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Properties

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Save a one-line value | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Save long text or code | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |
| Put the value back as stored | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Node table

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Filter the node table by keyword<br><small>Pressed in the table: its scope and other filters stay as they are.</small> | <kbd>/</kbd> | <kbd>/</kbd> |
| Move to the next or previous row<br><small>From anywhere in the table but a field or a choice, across pages; in the keyword filter too, with something typed.</small> | <kbd>↓</kbd> / <kbd>↑</kbd> | <kbd>↓</kbd> / <kbd>↑</kbd> |
| Turn to the next or previous page of rows | <kbd>→</kbd> / <kbd>←</kbd> | <kbd>→</kbd> / <kbd>←</kbd> |
| Tick or untick the row you are on | <kbd>Space</kbd> | <kbd>Space</kbd> |
| Select only the row’s node and center it<br><small>As a click on the row does, from anywhere in the table but a field or a choice, or from the keyword filter with something typed; a node the canvas hides is shown.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Add a row to the selection, or take it out | <kbd>⌘</kbd>-클릭 | <kbd>Ctrl</kbd>-클릭 |
| Add the rows from the last one you clicked | <kbd>⇧</kbd>-클릭 | <kbd>Shift</kbd>-클릭 |
| Sort by another column as well<br><small>On a column header, after the first column.</small> | <kbd>⇧</kbd>-클릭 | <kbd>Shift</kbd>-클릭 |
| Empty the keyword filter | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Resizable panes

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Put a resized pane back to its default height<br><small>With the bar between two panes focused: the AI agent’s plan, the Review dialog’s independent check. A double-click does it too.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Move the bar up or down | <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> |
| Make the pane its smallest or largest | <kbd>↖</kbd> / <kbd>↘</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> |

### Skill packs

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Save the skill pack you are editing | <kbd>⌘</kbd><kbd>↵</kbd> | <kbd>Ctrl</kbd>+<kbd>Enter</kbd> |

### Settings

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Save the key or secret you are editing<br><small>In Keys &amp; Secrets.</small> | <kbd>↵</kbd> | <kbd>Enter</kbd> |
| Stop editing it, keeping what was stored | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Projects

| 동작 | Mac | Windows·Linux |
| --- | --- | --- |
| Close the search results<br><small>In Search entities across your projects.</small> | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

<!-- shortcuts:end -->

## 데스크탑 앱에서 {#desktop-app}

데스크탑 앱 기본 메뉴의 추가 단축키입니다([데스크탑 앱](desktop.md#menus)).

| Mac | Windows, Linux | 동작 |
|---|---|---|
| ⌥⌘, | — | Desktop Settings 열기(Windows/Linux: **File → Desktop Settings…**). |
| ⌘0, ⌘+, ⌘- | Ctrl+0, Ctrl++, Ctrl+- | 창 배율: 실제 크기, 확대, 축소. |
| ⌃⌘F | F11 | 전체 화면 전환. |
| ⌘W | — | Mac 창 닫기(앱 유지; Windows/Linux에서는 **Ctrl+W** 의도적 비활성화). |
| ⌘Q | Ctrl+Q(Linux), Alt+F4(Windows) | 종료. |

데스크탑에서는 **⌘,**(**Ctrl+,**)와 **⌘/**(**Ctrl+/**)가 입력칸 안에서도 동작하며, 실행 중인 작업이 실수로 끊기지 않도록 **Reload**에는 단축키가 없습니다.

## 참고 {#next-see-also}

- [캔버스](canvas.md) · [데스크탑 앱](desktop.md) · [AI 에이전트](ai-agent.md)
