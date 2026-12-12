# AI 에이전트

**AI 에이전트**는 사용자 세션에서 클라이언트 측으로 동작합니다. 모델 호출은 앱에서 선택한 AI 제공자로 직접 전송되며, 대화·계획·세션 범위·프로젝트 메모리는 계정별로 기기에만 저장됩니다(VINEYARD 서버 미전송).

## AI 에이전트 패널 {#the-ai-agent-panel}

**Run ▸ Ask the AI agent…**, 툴바 버튼, 또는 **G** 다음 **A**로 플로팅 패널을 엽니다(제목 표시줄 드래그로 이동, 더블클릭으로 최대화, 테두리 드래그로 크기 조절).

- **세션 스위처:** 이전 대화 검색(**Search chats…**), **New** 대화 시작, 인라인 **Rename**, 중요 대화 상단 **Pin**(실행 중인 대화는 점멸 점 표시).
- **Setup 서랍** (3개 탭):
    - **Session scope** (현재 대화 전용): **Rules**, **Already allowed**, **Hosts nothing may collect from**(하위 도메인 포함; 플러그인·검색·페이지 읽기·명령에 강제 적용), **Tools ruled out**.
    - **Project memory:** 프로젝트의 모든 대화가 공유하는 영구 메모.
    - **Settings:** 제공자·모델·API 키, **모델 기능 배지**(**Tools**, **Reasoning**, **Image**, **PDF**, **JSON Schema**, 컨텍스트 크기 — **Probe / edit inputs**로 비전/PDF 프로브 및 수동 재지정), 선택적 **Fast-vs-Strong 라우팅**(계획·압축·복구·독립 검증용 **Utility model** 및 **Parallel worker model**), **Advanced** 재지정(**Temperature**, **Max output tokens**, **Context window**, **Seed**).
- **⋯ 메뉴:** **Export this conversation as HTML**(단독 HTML + **Save as JSON** 포함), **Open the agent's working folder**(데스크탑 전용), **Delete conversation…**.

<figure class="vy-shot" markdown="span">
  ![Setup이 열린 AI 에이전트 패널](../assets/guide/ai-setup.webp){ width="800" loading=lazy }
  <figcaption>Setup의 Session scope 탭이 열린 AI 에이전트 패널. 입력창 위 칩에서 적용 모드, 명령, 후속 턴, 추론 강도, 컨텍스트 점유율을 확인·변경합니다.</figcaption>
</figure>

### 상태 칩 {#status-chips}

메시지 입력창 위 칩으로 현재 대화의 설정을 덮어쓸 수 있습니다(**Follow my settings**로 계정 기본값 복귀, **Follow-up**은 다음 메시지 1회 적용).

- **적용 모드:** **Review everything**, **Review everything (AI-assisted)**(기본; 비권장 항목 사전 해제), **Apply automatically**(주황 칩) + **Stop and ask before anything is removed or overwritten** 및 **Have an independent check test each inference**(검토 창에 **Check** 열과 **Independent check** 창 추가).
- **Commands** *(데스크탑 전용)*: **Do not run commands**, **Ask every time**, **Ask only for risky commands**, **Never ask**(빨간 칩).
- **Follow-up:** **Keep working after this turn, on its own**으로 지정 턴 수만큼 자동 연속 작업(**Apply automatically** 필요).
- **Effort:** 대화별 추론 강도(**Provider default** 또는 **Off**~**Max**; 비추론 모델에서는 비활성).
- **컨텍스트 점유율 (`<pct>% · <limit>`):** 클릭하여 수동 [대화 압축](#conversation-compaction-token-compression) 실행.

<figure class="vy-shot" markdown="span">
  ![적용 모드 칩 메뉴](../assets/guide/ai-apply-menu.webp){ width="292" loading=lazy }
  <figcaption>첫 번째 칩 메뉴: 독립 검증을 켠 Apply automatically 상태.</figcaption>
</figure>

### 입력, 첨부, 방향 수정 및 탐색 {#composing-attachments-steering}

- **슬래시 명령 및 `@` 멘션:** `/`로 `/compact`, `/scope`, `/export`, `/new`, `/skill <이름>`을 호출하고 `@`로 그래프 노드를 멘션합니다. 빈 입력창에서 **↑**를 누르면 직전 질문을 불러옵니다.
- **멀티모달 첨부:** 클립 버튼, 드래그 앤 드롭, 붙여넣기(`⌘V` / `Ctrl+V`)로 **메시지당 최대 4개 파일** 첨부 — 이미지(`PNG`, `JPEG`, `WebP`, `GIF`, ≤5 MiB) 및 `PDF`(≤5 MiB, 모델 기능 배지 확인), 텍스트·로그·IOC 파일(`.txt`, `.log`, `.csv`, `.json`, `.eml`, `.yara`, `.stix` 등, ≤200 KiB, 모든 모델에서 비신뢰 데이터로 인라인). 대화와 함께 IndexedDB에 로컬 보관됩니다.
- **실행 중 방향 수정 (Mid-turn steering):** 턴 실행 중(검토 대기로 잠기지 않은 상태) **Steer the running turn…**에 수정 지시나 새 단서를 입력하면 다음 단계 직전에 주입됩니다.
- **대화형 질문 (`ask_analyst`):** 결정이 필요할 때 턴을 멈추고 클릭 가능한 선택지·자유 입력 배너(백그라운드 실행 시 모달)를 띄웁니다.
- **턴 점프 레일 및 Mermaid 다이어그램:** 3턴 이상 대화의 좌측에 미리보기 점프 레일이 나타납니다. ```` ```mermaid ```` 블록은 코드와 확대/이동 가능한 다이어그램(**Open larger view** 모달 포함)을 전환합니다.
- **Plan 스트립 및 도구 호출 접기:** 여러 도구 호출은 한 줄 요약(사용한 Skill Pack 이름 포함)으로 접히며 클릭해 펼칠 수 있습니다. 답변의 외부 이미지 URL은 자동 로드되지 않습니다.

<figure class="vy-shot" markdown="span">
  ![실행 중인 AI 에이전트 패널](../assets/guide/ai-agent-panel.webp){ width="800" loading=lazy }
  <figcaption>진행 중인 실행: 상단 Plan 스트립, 자동 후속 턴, 읽은 Skill Pack 이름을 표시하며 한 줄로 접힌 18개 도구 호출.</figcaption>
</figure>

### 조사 흐름 그래프 (`Investigation flow`) {#investigation-flow}

**Plan** 스트립 헤더의 **View investigation flow graph**를 클릭하면 대화 진행 DAG(**Seed**, **Steer**, 판정 배지가 붙은 **Goal**, 우선순위·상태·도구/워커 수가 표시된 **Lead**, **Derives / After / Pivots / Produces / Proves**로 연결된 **Evidence** 카드)를 실시간으로 확인합니다.

- 실행 중인 리드는 애니메이션으로 표시되며, Evidence 카드에는 스테이징 상태(**APPLIED**, **PENDING**, **DISCARDED** 등)와 독립 검증 판정이 붙습니다(**Hide rejected**, **Active only**, **Retired** 필터 지원).
- 노드를 클릭하면 상위/하위 계보를 강조하고 하단 인스펙터(**Open Review**, **Locate on canvas** 또는 더블클릭)를 엽니다. 캔버스에서 노드/엣지를 선택한 상태로 열면 해당 카드로 자동 중앙 이동합니다.

## 대화 닫기와 삭제 {#closing-and-deleting-a-conversation}

- **닫기**(**×** 또는 **Esc**)는 진행 중인 턴을 멈추지 않습니다. **Tasks**나 세션 스위처에서 언제든 다시 열 수 있습니다.
- **삭제**(**⋯ → Delete conversation…**)는 확인 후 진행 중인 턴과 플러그인 실행을 중지하고, 미적용 변경 세트를 폐기(이미 적용된 그래프 변경은 유지)하며 기기에서 대화·범위·계획을 제거합니다.

## 에이전트가 할 수 있는 작업 {#what-the-agent-can-do}

모든 그래프 쓰기는 적용 모드를 따르며, 각 턴은 **Step budget**으로 제한됩니다(병렬 워커와 `challenge_claim`은 단계 예산의 5배인 별도 한도 사용).

| 기능 | 도구 | 제한 및 참고 |
|---|---|---|
| **그래프 조회·필터** | `list_node_types`, `graph_stats`, `read_nodes`, `find_nodes`, `get_node`, `read_edges`, `node_neighbors`, `similar_hashes`, `get_selection`, `filter_nodes` | 라이브 그래프 읽기 전용(엣지에 증거 등급·`corroborated_by` 포함; 에이전트는 등급 설정 불가). `filter_nodes` 정규식은 백그라운드 워커에서 안전 실행. |
| **구조·패턴 분석** | `find_paths`, `neighborhood`, `common_ground`, `aggregate_values`, `graph_structure`, `rank_nodes` | 읽기 전용. 50링크 초과 공유 인프라 허브는 기본 건너뛰고(건너뛴 노드 보고) 설치된 Type Pack 정규화 규칙을 적용. |
| **지표 추출** | `extract_indicators` | 15종 IOC 로컬 추출(무해화 표기 복원, 지갑 체크섬 검증, 설치 타입 매핑). 단독으로는 스테이징하지 않음. |
| **중복 탐지·병합** | `find_duplicates`, `merge_nodes` | Type Pack 규칙으로 중복을 묶어 병합 스테이징(한 번에 최대 20개 흡수). [중복과 병합](#duplicates-and-merging) 참고. |
| **그래프 편집** | `create_node`, `update_node`, `delete_node`, `create_edge`, `update_edge`, `delete_edge`, `read_staged`, `drop_staged` | 적용 모드, 삭제/덮어쓰기 멈춤, 독립 검증 적용. |
| **설치 플러그인 실행** | `list_plugins`, `invoke_plugin` | 설치 플러그인 실행(같은 턴의 `staged_*` 노드도 대상 가능) 후 별도 변경 세트로 스테이징. 제외 호스트·다이제스트 검증 강제. |
| **웹 검색·페이지 읽기** | `web_search`, `fetch_page` | [웹 검색 및 페이지 읽기](#web-search-and-page-reading) 설정 적용; 제외 호스트 차단 및 `no-referrer` 전송. |
| **계획·질문·병렬 조사** | `update_plan`, `prove_goal`, `ask_analyst`, `investigate_in_parallel`, `read_findings`, `challenge_claim` | 호출당 병렬 워커 최대 5개(각 8단계; 중첩 분산·병합 불가), 턴당 `challenge_claim` 최대 8회. |
| **메모리·스킬·화면 이동** | `remember`, `consolidate_memory`, `list_skills`, `load_skill`, `select_node` | 메모리는 **Project memory size** 제한; 스킬은 실행 가능한 플러그인 필요; `select_node`는 캔버스에 최대 200개 노드/엣지 포커스(보기 전용). |
| **셸 명령** *(데스크탑)* | `run_command` | **Commands** 칩/설정 제어; 프로젝트 작업 폴더에서 실행(기본 2분, 최대 10분); 한 줄 전용(보이지 않는 문자·bidi 거부); 제외 호스트 차단. |
| **작업 폴더 파일** *(데스크탑)* | `list_files`, `read_file`, `write_file`, `edit_file`, `delete_file` | 프로젝트 작업 폴더 내부로 제한(덮어쓰기 백업, 삭제 시 `.vineyard-trash/` 이동). Windows 바로가기/셸 파일(`.url`, `.lnk`, `.scf`, `.library-ms`, `.searchConnector-ms`, `desktop.ini`) 거부. |

### 중복과 병합 {#duplicates-and-merging}

`find_duplicates`는 Type Pack 식별자나 `duplicate_key`(예: 전화번호 `e164`)가 같은 노드를 묶고, `merge_nodes`는 캔버스와 동일한 병합을 스테이징합니다([노드 병합하기](canvas.md#merging-nodes) — 빈 필드 채우기, `tlp` 상향, 출처/목록 필드 합집합, 링크 이동·확증, 스테이징 이후 변경된 중복 건너뛰기). 병렬 워커는 직접 병합하지 않고 메인 에이전트에 보고합니다. **Apply automatically**에서도 삭제·덮어쓰기 멈춤이 켜져 있거나 독립 검증이 기각하면 검토를 위해 멈춥니다.

## 웹 검색 및 페이지 읽기 {#web-search-and-page-reading}

**Settings → AI agent**에서 설정하며 다음 질문부터 적용됩니다. **Allow web search**를 끄면 에이전트와 워커에서 `web_search`·`fetch_page`가 모두 제거됩니다.

### 검색 제공자 {#search-provider}

검색어는 프로젝트 내용에서 생성되어 선택한 제공자로 전송됩니다(키와 SearXNG 주소는 **This device only**로 서버에 전송되지 않습니다).

| 제공자 | 경로 | 키 | 사용 환경 |
|---|---|---|---|
| **Serper / Brave (VINEYARD 서버 경유)** *(기본 Serper)* | `auxiliary.vineyard.run` → Serper / Brave | 없음 | 로그인 모드(웹·데스크탑); 로컬 모드에서는 **DuckDuckGo**로 폴백 |
| **Serper / Mojeek / Exa / DeepSeek (본인 키)** | 앱 → 제공자 | 필수 | 웹·데스크탑 |
| **Brave / Kimi (본인 키)** | 데스크탑 앱 → 제공자 | 필수 | 데스크탑 전용(웹에서는 서버 Serper로 폴백) |
| **SearXNG (자체 호스팅)** | 앱 → 본인 서버(`formats: [json]` + CORS) | 없음 | 웹·데스크탑 |
| **Jina** | 앱 → Jina | 선택(미입력 시 강한 속도 제한) | 웹·데스크탑 |
| **DuckDuckGo** | 데스크탑 앱 → DuckDuckGo | 없음 | 데스크탑 전용(VPN/데이터센터 IP에서 *불안정*) |

### 페이지 읽기 모드 {#reading-a-page}

| 모드 | 동작 |
|---|---|
| **Whichever works** *(기본)* | 데스크탑은 직접 가져오기 우선(실패 시 `r.jina.ai`), 웹은 `r.jina.ai` 우선(실패 시 직접 가져오기). HTML을 Markdown으로 변환. |
| **Reader service (r.jina.ai)** | 항상 `r.jina.ai` 경유(열람 URL이 전달되며 리다이렉트가 원격에서 추적됨). |
| **Direct, converted to Markdown** | 제3자 없이 직접 가져오기(웹은 CORS 필요; 데스크탑은 루프백·사설망 차단 및 리다이렉트 제외 호스트 검사). |
| **Direct, exactly as served** | 변환 없는 직접 가져오기(JSON·일반 텍스트용; HTML은 컨텍스트 소모 큼). |

**Desktop app** 아래 **Allow non-standard ports**(기본 꺼짐)를 켜면 루프백·사설망 차단을 유지한 채 80/443 외 포트로 직접 가져올 수 있습니다.

## AI 에이전트 설정 {#ai-agent-settings}

**Settings → AI agent**(**⌘,** / **Ctrl+,**)에서 계정 기본값을 설정합니다(로컬 모드는 기기 저장; API 키·대화 기록은 **This device only**이며 키는 **Settings → Keys & Secrets**에서 관리).

- **Behaviour:** **Planning before a turn**(*Automatic* / *Every turn* / *Off*), **Reasoning effort**(기계적 유틸리티 호출은 *Low* 상한), **Step budget**(기본 50, 1–200), **Project memory size**(기본 50개, 10–200), **Compaction threshold**(기본 70%, 30–75%), **Allow web search**, **Show reasoning**, **Show token usage**, **Re-arrange the graph after each turn**.
- **Desktop app:** 기본 **Run commands on this machine** 정책 및 **Allow non-standard ports**.
- **Generation & Prompts:** 기본 **Temperature**, **Top-p**, **Max output tokens**, **Seed**(기기별 **Setup → Settings → Advanced** 우선), 사용자 지정 **System prompt**(≤40,000자) 및 **Independent review prompt**(≤20,000자, **Reset to default** 지원).

### 검토 및 적용 {#review-and-apply}

기본 적용 모드(**Review everything** / **AI-assisted** / **Apply automatically**), **Stop and ask before anything is removed or overwritten**(기본 켜짐), **Have an independent check test each inference**(기본 꺼짐), **Verification limit**(기본 50, 1–500).

## 대화 압축 (토큰 압축) {#conversation-compaction-token-compression}

긴 대화는 예상 입력이 **Compaction threshold**(기본 컨텍스트 창의 70%, 미확인 모델은 64,000토큰 가정)에 도달하면 자동 압축되며, `/compact` 또는 **컨텍스트 점유율** 칩 클릭으로 수동 실행할 수 있습니다.

- **최근 4턴**은 항상 원문 그대로 유지됩니다.
- 이전 턴은 **Utility model**(또는 메인 모델, 추론 강도 **Low** 상한)로 핵심 지표·증거·결정·미해결 질문을 ≤200단어로 요약합니다(바이너리 첨부파일은 `[attached: name (kind)]` 스텁으로 대체).
- 화면에 보이는 대화와 내보내기 기록은 원본 그대로 유지되며, 요약 호출이 실패해도 기록이 손실되지 않습니다.

## 참고 {#next-see-also}

- [Skill Pack 사용하기](skillpacks.md) · [작업 및 실행](tasks.md) · [플러그인 실행](running-plugins.md)
