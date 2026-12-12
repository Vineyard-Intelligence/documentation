# Properties 패널

**Properties** 패널(우측 상단, Tasks 위)은 캔버스에서 선택한 노드 1개, 엣지 1개, 또는 다중 선택 개수(**Show in node table** 포함)를 표시하며 공동작업자·플러그인·AI 에이전트의 변경을 실시간 반영합니다.

## 열람 전용 {#view-only}

편집 권한이 없을 때(공개 링크 또는 열람 전용 공동작업자) 상단에 *View only*가 표시됩니다. 값 조회·검색·복사는 가능하지만 **+ Field**·**Remove field…**·JSON **Edit**는 비활성화됩니다. **Re-verify**는 실행할 수 있으나 적용에는 편집 권한이 필요합니다. 로컬 모드는 항상 편집 가능합니다.

## 노드 {#a-node}

상단에 아이콘, 라벨, **ID**, 정규화 **Type**(`infrastructure.domain`), 현재 세션의 최근 작성자, 보기 전환(**Table**, **Document**, **JSON** — 기기별 기억)이 표시됩니다.

### 그리드 및 찾기 {#the-grid}

**Table** 보기에서는 Type Pack이 선언한 필드가 먼저(`*`는 필수 필드), 미선언 필드는 아래 **Added fields**에 표시됩니다. 각 행 앞에 현재 값 종류 마커(`—` 비어 있음, `T` 텍스트, `#` 숫자, 스위치 불리언, `{}` 객체, `[]` 목록)가 붙습니다. 이름·값에 마우스를 올리면 설명과 전체 미리보기를 볼 수 있고, 열 경계선을 드래그해 너비를 조절합니다.

상단의 **Find a field or value**는 이름·값으로 필터링(대소문자 무시, 노드 전환 시 유지, `AS64496`은 `64496`과 일치)하며 **Hide empty**는 비어 있는 선택 필드를 숨깁니다(*This device only*).

## 값 읽기 및 편집 {#reading-values}

<div id="editing-a-value"></div>

값은 저장 데이터를 바꾸지 않고 내용에 맞춰 표시됩니다. 값 끝의 **›**를 클릭하면 인라인 상세 보기가 펼쳐지고, 값을 클릭(또는 **Tab**, 캔버스에서 **Enter**/**F2**)하면 편집할 수 있습니다.

| 값 종류 | 표시 및 인라인 상세 (**›**) | 편집 |
|---|---|---|
| **텍스트 / 긴 텍스트** | 첫 줄 + `+N lines`; **›**에서 전체 본문·**Find**·**Copy**. | 한 줄(**Enter** 저장) 또는 여러 줄(**⌘Enter** / **Ctrl+Enter** 저장). |
| **코드 / 원본 레코드** | 고정폭 첫 줄; **›**에서 줄 번호, YARA/Sigma/PGP/WHOIS 강조, **Find**, **Wrap**, **Copy**, **Download**, **Edit**. | 코드 편집기(**Save** 버튼). |
| **URL / 이메일 / IP / CIDR / 해시** | 호스트·도메인, `v4`/`v6` 특수 대역, 축약 해시+알고리즘 표시; **›**에서 구성요소 분해, **Defanged** 토글, 동일 프로젝트 내 연관 노드 목록. | 입력 중 실시간 형식·체크섬 피드백. |
| **암호화폐 주소** | 체인 + 체크섬 배지(EIP-55, Base58Check, Bech32/m); **›**에서 형식·네트워크 및 체인이 명확할 때 블록 탐색기 확인 링크. | 실시간 체크섬 피드백. |
| **날짜 / 시각 / 선택 / 불리언 / 색상** | `datetime`은 UTC+상대 시각 표시; `boolean`은 미수집(`—`)과 `false` 구분; 미목록 enum은 `(not in type)` 표시. | 날짜 선택기, 검색형 선택 목록, 스위치, hex 색상 선택기(즉시 저장). |
| **목록 (`array` 또는 텍스트 목록)** | 칩 + 개수; **›**에서 항목별 메뉴 및 **Edit as text**. | 입력 후 **Enter**로 추가, **×**로 제거(단일 타입 목록은 타입 유지; 혼합·빈 숫자 목록은 **JSON**에서 편집). |
| **JSON (`object` / 중첩 목록)** | 한 줄 미리보기; **›**에서 접기/펼치기 **Tree**, **Find**, 경로 복사, **Raw**. | **{ }**로 JSON 편집기 열기(**Save** 시 검증·저장, **Cancel**/**Esc** 취소). |

텍스트·숫자·날짜·코드 필드에서 **Esc**는 저장된 값으로 되돌리며, 포커스를 벗어나면 자동 저장됩니다.

## 저장, 검증 및 동시 편집 {#saving-and-checks}

- **타입 검증:** 저장 전에 Type Pack 선언(타입, enum, `validator.regex`, `min`/`max`)을 검사합니다(변경한 필드만 검사, 미선언 **Added fields**는 미검사). 실패 시 사유를 표시하고 입력값을 유지합니다.
- **데이터 안전 제한:** 모든 쓰기(UI, 플러그인, AI 에이전트, JSON 가져오기)에 노드당 **256 KB**(JSON 편집기 입력 1 MB), 최대 **200단계 중첩**, 64비트/안전 정수 범위(`2^53` 초과 큰 ID는 문자열로 따옴표 처리), 신규 JSON 내 `__proto__`·`constructor`·`prototype` 키 금지가 적용됩니다.
- **동시 편집:** 공동작업자나 플러그인의 변경은 실시간 반영되며 현재 입력 중인 필드는 덮어쓰지 않습니다. 저장 시 변경한 필드만 기록합니다(**JSON** 편집기는 타인이 수정한 필드를 덮어쓰기 전에 확인).

## 값 메뉴 {#the-value-menu}

값(또는 **›** 안의 목록 항목)에 마우스를 올려 **⋯**를 클릭합니다.

- **Copy**, **Copy defanged**(URL·호스트·이메일·IP 무해화 — [라벨 복사하기](canvas.md#copying-labels)), **Copy refanged**(무해화 저장 시).
- **Search the graph** — 복원된 값으로 [노드 표](canvas.md#search)를 검색합니다.
- **지표 액션** (IP/CIDR, 도메인, URL, 이메일, 전화번호, 파일 해시, CVE, BTC/TRON/EVM 주소 — 노드 자체 식별자나 인증서/지문 해시 제외): 이미 그래프에 있으면 **Go to …**(및 **Select it and run plugins…**), 검토 대기 중이면 **Review the staged …**, 없으면 **New … node…**로 필드명 라벨 링크와 함께 스테이징합니다.
- **Open in browser…** — `http(s)://` URL 전용(호스트 및 punycode 유니코드 확인 후 열기).
- **Remove field…** — 미선언 필드 삭제(확인 필요).

## 필드 추가 및 삭제 {#adding-and-removing-fields}

그리드 하단의 **+ Field**로 미선언 필드를 즉시 추가할 수 있습니다(스테이징 없음).

- 이름은 snake_case(`^[a-z][a-z0-9_]*$`, ≤31자)이며 기존·선언 필드나 `constructor`/`prototype`은 사용할 수 없습니다. **Suggested**는 `notes`, `tags` 및 같은 타입 노드에서 자주 쓰인 커스텀 필드를 추천합니다.
- **Text**, **Number**, **Boolean**, **Array**, **Object** 중 선택해 비어 있지 않은 값을 입력합니다(**⌘Enter** / **Ctrl+Enter**로 바로 추가).
- 미선언 필드는 **⋯ → Remove field…**로 제거합니다(선언 필드는 값을 비우거나 선택 필드를 **JSON** 보기에서 삭제).

## 플러그인 원본 결과 {#plugin-raw-results}

`ctx.retain` 또는 `ctx.retainExcerpt`를 사용하는 플러그인은 **호출 이름(`op`)당 최근 성공(HTTP 2xx, 비바이너리) 응답 1건**만 숨김 읽기 전용 `__plugin_results` 슬롯에 보관합니다(요청 URL·요청 헤더·`content_type` 외 응답 헤더는 저장하지 않음).

- **Table → Plugin raw results**(**+ Field** 아래, 비어 있으면 숨김)에서 플러그인별 용량과 메타데이터(호출명, 시각, 플러그인 버전, HTTP 상태, `excerpt`/`truncated` 배지)를 확인하고, 행을 클릭하면 온디맨드로 불러온 검색형 JSON 트리(**Find**, 키 클릭으로 경로 복사, 값 클릭으로 복사)를 엽니다.
- 펼친 행의 **⋯** 메뉴에서 **Copy JSON**, **Save JSON**, **Delete this result**를 실행합니다(플러그인 그룹별 일괄 삭제 및 **Project ▸ Delete all plugin results…** 지원).
- **공개 프로젝트:** 공개 링크 열람자도 저장된 원본 결과를 읽을 수 있습니다. 원본 결과가 있는 프로젝트를 공개로 바꿀 때 **Delete results and publish** / **Publish anyway**를 확인합니다. 플러그인별 보관 여부(**Latest** / **Off**)는 [플러그인 실행](running-plugins.md#the-pre-run-form)에서 전환합니다.

## Document 및 JSON 보기 {#document-and-json-views}

- **Document:** 노드를 한 페이지로 정리해 표시합니다(식별자, 스칼라 필드, 긴 텍스트/코드 블록, *Not collected* 필드, **Source** 시각 및 로그인 시 **Who created and changed it** 활동 로그 조회, 라벨·등급별 클릭 가능 **Edges**, 모든 데이터를 UTC 코드 블록으로 안전하게 복사하는 **Copy as Markdown**).
- **JSON:** 공개 데이터를 들여쓴 **Raw** JSON 또는 검색형 **Tree**(**Find**로 일치 항목·상위 컨테이너 필터링, 키 클릭으로 경로 복사)로 보여줍니다. **Copy JSON**과 일괄 **Edit**를 지원합니다(필드 삭제·동시 편집 덮어쓰기 전 확인, 미저장 상태에서 노드 전환 시 **Copy your JSON** 안내).

## 엣지 {#a-link}

엣지를 클릭하면 `from → to` 양 끝, **ID**, 라벨 작성자(*Edited here*, *Written by the assistant*, *Written by \<plugin\>*), **Evidence** 등급 및 평가자, 편집 가능한 **relation**(≤1,024자, 빈 값 불가)과 **confidence**(수동 선택은 **asserted** 또는 **unassessed**), 그리고 작성자가 함께 기록한 읽기 전용 메타데이터 **Recorded with this link**(`corroborated_by` 포함)가 표시됩니다.

### 증거 등급 {#evidence-grades}

모든 엣지는 하나의 증거 등급을 가지며 캔버스에서 고유한 선 스타일로 그려집니다(높은 순).

| 등급 | 선 스타일 | 의미 | 출처 |
|---|---|---|---|
| `assessed` | 실선 | 독립 검증을 통과해 유지됨. | 독립 검증 또는 적용된 **Re-verify** |
| `asserted` | 긴 점선 | 분석가가 수동으로 보증함(자동 검증 아님). | 수동 엣지 생성 또는 수동 등급 지정 |
| `recorded` | 중간 점선 | 도구가 직접 관측했거나, 한쪽 끝의 필드가 상대를 명시하거나, 서로 다른 수집기 2곳 이상이 확증함. | 플러그인·에이전트 실행, 값 메뉴 링크, 다중 수집기 확증 |
| `circumstantial` | 짧은 점선 | 증거와 모순되지 않으나 무관한 설명도 가능함. | 독립 검증 또는 **Re-verify** |
| `contested` | 굵은 주황선 | 검증에서 기각되었으나 분석가가 유지함. | 독립 검증 또는 **Re-verify** |
| `unassessed` | 점선 | 자동 검증이나 직접 관측 근거가 없음. | 공유 속성 링크, 미검증 AI 추론, 수동 초기화 |

**모델 없이 자동 부여되는 등급 규칙:**

- 수집기의 직접 발견(예: DNS Lookup `resolves to`, crt.sh `subdomain`), 한쪽 필드가 상대를 명시(예: `profile_url` 일치), 또는 서로 다른 두 번째 수집기가 동일 표현으로 확인 → **`recorded`**(`corroborated_by`에 추가; 같은 플러그인 재실행이나 에이전트 동의는 확증에 미포함).
- 기존 노드 간 공유 속성 링크(예: 같은 등록기관·네임서버) 또는 미검증 AI 추론 → **`unassessed`**.
- 직접 그린 엣지 → **`asserted`**.

등급은 기록 시점의 근거를 나타내며 편집이나 후속 조사를 막지 않습니다.

### 재검증 (`Re-verify`) {#re-verify}

엣지의 **Re-verify**를 클릭하면 [AI 에이전트](ai-agent.md) 모델 키로 현재 그래프 맥락에서 링크를 다시 평가해 **Re-verification** 검토 세트로 스테이징합니다. 판정 결과는 *still valid* → `assessed`, *inconclusive* → `circumstantial`, *stale* → `contested`로 반영되며(엣지를 삭제하지 않고 *not checked*는 등급을 낮추지 않음), 옆 화살표의 **Re-collect with the agent**로 새 AI 대화에서 최신 증거 재수집을 요청할 수 있습니다.

## 참고 {#next-see-also}

- [캔버스](canvas.md) · [플러그인 실행](running-plugins.md) · [AI 에이전트](ai-agent.md#review-and-apply)
