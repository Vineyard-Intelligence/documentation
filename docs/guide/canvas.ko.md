# 캔버스

캔버스는 노드와 엣지를 탐색·배치·편집하는 주 작업 공간입니다. 보기 제어는 **캔버스 툴바**(좌측 상단)와 **상단 메뉴 바**(**Project / Edit / View / Run**) 양쪽에 동기화되어 있으며, 모든 명령은 [커맨드 팔레트](shortcuts.md#command-palette)(**⌘K** / **Ctrl+K**)에서도 검색할 수 있습니다.

## 보기 제어 및 오버레이 {#overlays}

| 항목 | 동작 | 위치 |
|---|---|---|
| **Fit view** (**F**) | 모든 노드가 보이도록 화면에 맞춥니다. | 줌 컨트롤, View |
| **Layout** (**L** / **⇧L**) | 그래프 레이아웃을 적용하거나 현재 레이아웃으로 재배치합니다. | 툴바, View |
| **Zoom controls** | 우측 상단 줌 바(`-`, `%`/100% 초기화, `+`, **Fit view**)를 토글합니다. | 툴바, View |
| **Minimap** | 우측 하단 미니맵을 토글합니다. | 툴바, View |
| **Legend** | 좌측 하단 노드 타입·증거 등급 범례를 토글합니다. | 툴바, View |
| **Grid** / **Snapline** | 배경 격자와 노드 드래그 정렬 안내선을 토글합니다. | 툴바, View |
| **Filter** | 라벨·타입·증거 등급·연결 없음 기준으로 숨깁니다([숨기기](#hiding)). | 툴바 |
| **Show all hidden** | 모든 숨기기 규칙을 해제합니다. | View |
| **Types**, **Properties**, **Tasks**, **Messages**, **Node table** | 작업 공간 패널을 표시하거나 숨깁니다(로컬 모드에서는 **Messages** 없음). | View |
| **Reset panel layout** | 패널 배치를 기본값으로 복원합니다(그래프 노드 위치는 유지). | View |
| **Saved views** | 노드 위치·줌·숨기기 규칙·패널 배치를 이름으로 저장·복원합니다([저장된 뷰](#saved-views)). | View |

<figure class="vy-shot" markdown="span">
  ![범례와 미니맵](../assets/guide/canvas-overlays.webp){ width="800" loading=lazy }
  <figcaption>좌측 하단 범례(그래프 내 타입·개수·증거 등급)와 우측 하단 미니맵(현재 보기 영역).</figcaption>
</figure>

### 범례 {#legend}

좌측 하단 범례는 현재 그래프에 존재하는 노드 타입을 나열합니다(클릭으로 해당 타입 전체 선택, **Shift**-클릭으로 선택 추가, 호버 시 다른 타입 흐리게 표시, 눈 아이콘으로 숨기기/보이기). 아래 **Evidence** 키는 엣지 증거 등급별 선 스타일과 개수를 보여주며 클릭으로 해당 등급 엣지를 숨기거나 다시 표시합니다([증거 등급](properties.md#evidence-grades)). 같은 두 노드 사이의 다중 엣지는 자동으로 호 형태로 벌어져 각각 클릭할 수 있습니다.

## 상단 메뉴 바 {#top-menu-bar}

### Project

- **Project settings…** — **General**(소유자 편집 가능한 **Project name**·**Description**, 프로젝트 나가기/삭제), **Access**(공유 링크, 소속 조직, 열람·편집 권한; [플러그인 원본 결과](properties.md#plugin-raw-results)가 있을 때 공개로 전환하면 **Delete results and publish** / **Publish anyway** 확인), **People**(사용자명으로 공동작업자 초대 및 View only / Can edit 설정). 로컬 모드는 **General**만 표시.
- **Export graph (JSON)** / **Import graph (JSON)…** — 그래프 스냅샷 내보내기/가져오기([내보내기 및 가져오기](#export-graph-json)).
- **Activity log…** — 로그인 프로젝트 멤버용 필터링·내보내기 가능 활동 로그([활동 로그](#activity-log)).
- **Delete all plugin results…** — 보이는 필드·노드·엣지는 유지한 채 프로젝트 전체의 [플러그인 원본 결과](properties.md#plugin-raw-results)를 삭제.
- **Add from Marketplace…** — 현재 프로젝트에 팩 설치([둘러보기 및 설치](installing.md)).

<figure class="vy-shot" markdown="span">
  ![Project settings, Access 탭](../assets/guide/project-settings.webp){ width="800" loading=lazy }
  <figcaption>Project settings → Access: 프로젝트 링크, 소속 조직, 열람·목록·편집 권한.</figcaption>
</figure>

### Edit 및 Run

- **Edit** (툴바 동일): **Select all**, **Select connected / outbound / inbound neighbors (1 hop)**(반복 클릭으로 홉 확장), **Invert selection**, **Select isolated nodes**, **Clear selection**, **Merge selected nodes…**, **Copy labels** / **Copy labels, defanged**, **Paste indicators…**. 새 노드는 **Types** 패널이나 커맨드 팔레트(**Add node: \<타입\>**)에서 추가합니다.
- **Run**: **Ask the AI agent…**, **Run plugins…**, **Run the last plugins again on the selection**, **Skill packs**(실행 가능한 설치 팩 및 프로젝트 소유자용 **New skill pack**·**Import skill pack…**).

## 우클릭 메뉴 {#right-click-menus}

- **노드:** Run plugins…, Copy labels(및 defanged), Duplicate, Connect to…, Disconnect all(보이는 엣지만 삭제), Delete.
- **엣지:** Reverse direction, Delete.
- **선택 영역:** Run plugins…, Connect to…, Show in node table, Copy labels(및 defanged), Merge nodes…(2개 이상), Delete (N), Select all, Fit view.
- **빈 캔버스:** Run plugins…(전체 그래프), Select all, Fit view.

<figure class="vy-shot" markdown="span">
  ![노드 우클릭 메뉴](../assets/guide/canvas-context-menu.webp){ width="301" loading=lazy }
  <figcaption>노드 우클릭 메뉴.</figcaption>
</figure>

**Delete**, **Delete (N)**, **Disconnect all**은 되돌릴 수 없으므로 항상 확인을 거칩니다(**Cancel** 기본 포커스). 노드 삭제는 숨겨진 엣지까지 모두 제거하며, **Disconnect all**은 캔버스에 보이는 엣지만 끊습니다. **Esc**는 가장 앞의 메뉴·오버레이·대화 상자부터 순서대로 닫고 마지막에 선택을 해제합니다.

## 라벨 복사하기 {#copying-labels}

노드를 선택하고 입력칸·대화 상자 밖에서 **⌘C**(**Ctrl+C**)(또는 **Copy labels**)를 누르면 전체 라벨이 한 줄에 하나씩 복사됩니다.

**Copy labels, defanged**는 `hxxps://evil[.]example`, `admin[@]evil[.]example`, `203[.]0[.]113[.]7`, IPv6 `[:]`, 중첩 리다이렉트 URL, 점 표기 호스트/파일명(`dc01[.]corp`, `evil[.]exe`)을 무해화하며 해시·숫자·이미 무해화된 텍스트는 그대로 둡니다. **Settings ▸ Graph ▸ Defang when copying**을 켜면 **⌘C**가 기본적으로 무해화 복사합니다.

## 지표 붙여넣기 {#paste-indicators}

입력칸·대화 상자 밖의 캔버스에서 **⌘V**(**Ctrl+V**)를 누르거나 **Edit ▸ Paste indicators…**, 빈 캔버스 카드의 **Paste indicators**를 눌러 대량 IOC를 한 번에 추가할 수 있습니다.

로컬 무토큰 추출기(최대 200,000자)가 15종 지표(IPv4, IPv6, CIDR, 도메인, URL, 이메일, 전화번호, MD5, SHA-1, SHA-256, CVE, Bitcoin, Ethereum 형식, TRON, Telegram 핸들)를 찾습니다.

- **자동 refang:** `hxxp(s)`, 괄호·공백·이스케이프 점(`[.]`, `(.)`, `[dot]`, `\.`), `[@]`/`(at)` 등을 자동 복원하며 **Refang text**로 붙여넣은 본문을 제자리에서 복원할 수도 있습니다.
- **설치된 타입에 엄격 매핑:** 이미 그래프에 있는 지표는 **In graph**(비활성), 매핑된 지표는 **Ready**(체크 상태, 인라인 변경 가능), 매핑 타입이 없는 지표는 **Needs type**(체크 해제, 설치 Type Pack별 **Select type…** 선택기 제공)으로 표시됩니다.
- **검토 후 추가:** **All / Ready / Needs type**으로 걸러낸 뒤 **Review & add N**을 누르면 **Pasted IOCs** 변경 세트로 [검토 대화 상자](running-plugins.md#reviewing-a-runs-changes)가 열립니다.

<figure class="vy-shot" markdown="span">
  ![지표 붙여넣기 대화 상자](../assets/guide/paste-indicators.webp){ width="800" loading=lazy }
  <figcaption>지표 붙여넣기: 무해화 IOC 자동 복원, 기존 노드 In graph 표시, 설치 타입 자동 매핑, 미매핑 지표 인라인 타입 선택기.</figcaption>
</figure>

## 레이아웃 {#layouts}

레이아웃을 적용하면 노드 좌표를 재계산하고 화면에 맞춥니다.

<figure class="vy-shot" markdown="span">
  ![View, Layout 메뉴](../assets/guide/canvas-layouts.webp){ width="443" loading=lazy }
  <figcaption>View ▸ Layout(현재 활성 레이아웃에 체크 표시).</figcaption>
</figure>

| 레이아웃 | 적합한 상황 |
|---|---|
| **ForceAtlas2** *(기본)* | 일반 링크 분석 탐색; 연결된 엔티티 군집화. |
| **Stress (distance-preserving)** | 홉 거리를 화면 거리에 충실히 반영할 때. |
| **D3 Force** | 대안 힘 기반 배치. |
| **Concentric** / **Circular** / **Grid** | 겹침 없는 정형 배치. |
| **Hierarchical (Dagre)** / **Hierarchical (AntV Dagre)** | 방향성·계층형·트리 구조(넓은 그래프는 AntV Dagre가 더 빠름). |

## 노드와 엣지 숨기기 {#hiding}

툴바의 **Filter**(또는 [범례](#legend))로 프로젝트 데이터를 바꾸지 않고 화면만 정리할 수 있습니다.

- **Label contains…** (또는 **Show only matches**): 대소문자 무시 라벨 필터(`AS64496`은 `64496`과도 일치).
- **Hide nodes with no visible edges**: 다른 규칙 적용 후 보이는 엣지가 없는 노드 숨김.
- **Types** / **Evidence**: 체크 해제로 타입 또는 증거 등급 숨김(끝 노드가 숨겨진 엣지는 자동 숨김).

**Show all** 또는 **View ▸ Show all hidden**으로 해제합니다. 숨겨진 항목도 프로젝트에 남아 있어 플러그인·AI 에이전트·노드 표·내보내기에서는 그대로 읽히지만 캔버스에서는 선택되지 않습니다. 노드 표·활동 로그·공동작업자 따라가기·에이전트 `select_node`로 숨겨진 노드로 이동하면 요청 시 임시 표시되며 **Hide again**으로 다시 숨길 수 있습니다. 규칙은 [저장된 뷰](#saved-views)에 저장하지 않으면 새로고침 시 초기화됩니다.

## 패널 {#panes}

작업 공간은 **Types**(좌), 캔버스 + **Messages**(중앙, 로컬 모드 제외), **Properties** + **Tasks**(우)로 구성됩니다. 제목 표시줄 드래그로 이동, 경계선 드래그로 크기 조절, **×**로 닫고 **View**(또는 **Reset panel layout**)로 복원합니다. 단축키(`G T`, `G P`, `G K`, `Enter`/`F2`), 플러그인 실행, 에이전트 `select_node`는 닫힌 패널을 자동으로 다시 엽니다.

## 저장된 뷰 {#saved-views}

**View ▸ Saved views**는 현재 노드 위치, 줌/중심, [숨기기 규칙](#hiding), 패널 배치를 이름으로 저장합니다(같은 이름은 덮어쓰기). 뷰를 열면 이후 추가된 노드를 망가뜨리지 않고 저장 당시 배치를 복원합니다.

뷰는 **이 기기의 프로젝트·계정별**로 저장됩니다(프로젝트당 최대 20개, 공유 브라우저 용량 한도 적용 — 대화 상자의 **Other projects**에서 공간 확보; 서버 동기화나 공동작업자 공유 없음).

## 노드 표 {#node-table}

<div id="search"></div>

**View ▸ Node table**(또는 **⌘F** / **Ctrl+F**, 선택 영역의 **Show in node table**)로 캔버스 아래에서 노드를 정렬·필터·일괄 선택합니다(페이지당 100행).

- **열과 정렬:** **Type**, **Label**, **Fields**(단일 타입 필터 시 해당 타입 필드 최대 12개 열로 확장), **Edges**(0 = 고립 노드), **Added**, **Updated**. 헤더 클릭으로 정렬(자연 숫자 순, 빈 값 맨 뒤), **Shift**-클릭으로 다중 정렬.
- **필터 및 그래프 검색:** **All nodes** / **From selection**, 타입·캔버스 표시 여부(**Shown / Hidden**), **Filter by keyword**(타입·모든 속성 값, 대소문자 무시). 표 밖에서 **⌘F**나 **/**를 누르면 전체 노드를 검색하며 **⌘G** / **⇧⌘G**(**Ctrl+G** / **Ctrl+Shift+G**)로 결과를 순회합니다.
- **선택 및 이동:** 체크박스는 캔버스 선택과 동기화됩니다(**Select N on canvas**로 전체 페이지 필터 결과 일괄 선택). **↓** / **↑**로 행 이동, **←** / **→**로 페이지 이동, **Space**로 행 선택 토글, **Enter**(또는 클릭)로 해당 노드를 선택·중앙 이동합니다. **Zoom to node**를 켜면 확대까지 수행하며, 이동 리플 애니메이션은 **Settings ▸ General ▸ Motion ▸ Reduce motion**(*This device only*)에서 끌 수 있습니다. 표 단축키는 [단축키 — Node table](shortcuts.md#node-table)을 참고하세요.

## 엣지 그리기 {#drawing-edges}

출발 노드를 하나 이상 선택한 뒤 대상 노드를 **⌘-클릭**(Mac) / **Ctrl-클릭**(Windows/Linux)하거나, **C** 또는 우클릭 → **Connect to…** 후 대상을 클릭합니다. 관계 라벨을 입력하고 **Enter**를 누릅니다(**Shift**-클릭이나 **Reverse**로 방향 반전, **Esc**로 취소). 방향이 있는 `(from, to)` 쌍당 엣지는 1개이며 이미 연결된 쌍은 건너뜁니다.

<figure class="vy-shot">
  <video src="../../assets/guide/draw-edge.mp4" poster="../../assets/guide/draw-edge.webp" width="960" height="638" muted loop playsinline controls preload="none" aria-label="IP 하나를 클릭하고 다른 IP를 Shift-클릭한 뒤 AS 노드를 ⌘-클릭해 관계를 입력하고 Enter를 누르면 각 선택 노드에서 엣지가 생성됩니다."></video>
  <figcaption>IP 선택 후 다른 IP를 Shift-클릭 → AS 노드 ⌘-클릭 → 관계 입력 후 Enter.</figcaption>
</figure>

## 노드 병합하기 {#merging-nodes}

중복 노드(최대 21개)를 하나로 합치려면 선택 후 **Merge nodes…**(우클릭, **Edit → Merge selected nodes…**, 커맨드 팔레트)를 선택합니다.

- **Keep:** 링크가 가장 많은 노드가 기본 유지 대상으로 선택되며(변경 가능), Type Pack 기준 관계(*same identity*, *same e164*, 미일치 경고)를 표시합니다.
- **Fields:** 유지 노드에 비어 있는 필드는 다른 노드에서 채우고, 충돌 필드는 유지 노드의 값을 유지합니다. 예외 두 가지:
    - **`tlp`**는 병합 대상 중 **가장 엄격한** 등급을 자동 채택(절대 하향되지 않음).
    - **출처·목록 필드**(`source_report`, `created_by`, `tags`, `markings`, `references`)는 모든 노드의 항목을 중복 없이 합칩니다.
- **Links:** 흡수되는 노드의 링크는 유지 노드로 이동합니다(같은 링크는 확증 및 엄격 TLP 반영, 병합으로 등급이 오르면 *Graded by a merge* 표시).
- **서로 다른 타입 병합:** 구버전 타입을 신버전 타입으로 대체할 때는 대체 확인 체크박스를 켜야 하며, 링크와 더 엄격한 TLP만 이동합니다.
- **검토 스테이징:** **Review merge**를 누르면 **Merge** 변경 세트로 [검토 대화 상자](running-plugins.md#reviewing-a-runs-changes)가 열립니다(동일 노드를 건드리는 다른 검토가 대기 중이면 선행 처리 필요). 적용 시 필드와 링크가 모두 반영된 뒤 흡수 노드가 삭제됩니다.

## JSON 그래프 내보내기 및 가져오기 {#export-graph-json}

<div id="import-graph-json"></div>

- **내보내기 (`Project ▸ Export graph (JSON)`):** `project`, `exported_at`, `nodes`, `edges` 스냅샷 JSON을 내려받습니다(프로젝트 로드·재동기화 완료 후 실행).
- **가져오기 (`Project ▸ Import graph (JSON)…`):** VINEYARD 내보내기 파일을 읽어 노드·엣지를 새로 생성합니다(두 번 가져오면 중복 생성; STIX/MISP는 플러그인 팩으로 가져옴). [데이터 안전 규칙](properties.md#saving-and-checks)(필수 ID/타입/라벨 누락, 예약 JS 키, 200단계 초과 중첩, 안전 범위 초과 숫자, 용량 초과, 중복/끊긴 엣지)에 걸린 행은 제외하고 사유별로 요약합니다.

## 활동 로그 {#activity-log}

로그인한 프로젝트 멤버가 **Project ▸ Activity log…**로 조회합니다(로컬 모드 미지원). 생성·편집·삭제·멤버 변경을 UTC 시각으로 보여주며, 대상 클릭 필터링과 **Show on the canvas** 버튼을 제공합니다.

| 필터 | 일치 기준 |
|---|---|
| **Actor** | 기록 시점의 정확한 사용자명(에이전트·플러그인 쓰기는 적용한 분석가 계정으로 기록). |
| **Action** | 선택한 작업 종류(예: *Node deleted*, *Edge deleted*). |
| **Target** | 카테고리 또는 특정 노드·엣지(조준선 버튼으로 캔버스 선택 대상 지정). |
| **Period (UTC days)** | 시작일~종료일 포함 UTC 날짜 범위. |

**Export ▸ CSV / JSON**으로 조건에 맞는 행 최대 50,000건을 내려받습니다(UTC 시각, 요약 ≤256자, 편집 시 덮어쓴 값 최대 20개 필드 — 열람 전용 멤버 제외, CSV 수식 이스케이프 적용).

## 참고 {#next-see-also}

- [Properties 패널](properties.md) · [플러그인 실행](running-plugins.md) · [단축키](shortcuts.md)
