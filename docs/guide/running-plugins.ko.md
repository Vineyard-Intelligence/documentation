# 플러그인 실행

설치한 플러그인은 **Run plugins** 패널에서 실행하고 **Tasks**에서 추적하며, 그래프에 반영되기 전에 스테이징된 변경 사항을 직접 검토합니다.

## Run plugins 패널 열기 {#launch-surfaces}

- **노드, 선택 영역 또는 빈 캔버스 우클릭 → Run plugins…**
- **툴바 ▶ 버튼** 또는 상단 메뉴 **Run ▸ Run plugins…**
- **명령 팔레트 (**⌘K** / **Ctrl+K**):** 플러그인 이름을 입력하면 해당 플러그인이 체크된 상태로 패널이 열립니다(**Run**을 누르기 전에는 실행되지 않음).
- **다시 실행 (**Run ▸ Run the last plugins again on the selection**):** 직전 실행의 플러그인과 파라미터를 채운 채 현재 선택으로 패널을 다시 엽니다(파일·목록·비밀값은 제외, 프로젝트를 떠나면 초기화).

상단 범위 스위치로 **Selected (N)**(플러그인의 `consumes`와 일치하는 선택 노드; 칩의 **×**로 캔버스 선택은 유지한 채 대상만 제외 가능) 또는 **Whole graph (N)**(노드 입력이 없는 플러그인)을 고릅니다. 플러그인은 다음 그룹으로 나뉩니다.

- **Matches selection** — `consumes`가 현재 선택과 일치하는 플러그인(`N targets` 배지 표시).
- **Whole-graph / input via form** — `consumes`가 없는 플러그인(필요 시 현재 선택도 함께 전달됨).
- **Not applicable here** — 설치되었지만 일치하는 입력 타입이 없음.
- **Desktop only** — 브라우저에서 실행 불가.

원하는 플러그인을 체크하고(6개 초과 시 검색창 제공) **Run (N)**을 누릅니다.

<figure class="vy-shot" markdown="span">
  ![Run plugins 패널](../assets/guide/run-plugins-panel.webp){ width="800" loading=lazy }
  <figcaption>example.com 우클릭으로 연 Run plugins 패널: 범위 스위치, 선택 칩, 일치하는 플러그인 목록.</figcaption>
</figure>

## 파라미터, 설정 및 API 키 {#the-pre-run-form}

플러그인을 체크하면 입력 필드(텍스트, 숫자, 스위치, 드롭다운, 파일 드롭존 — 파일당 25 MB, 50개, 실행당 250 MB 제한)가 펼쳐집니다. `*` 표시 필수 항목을 채워야 **Run**이 활성화됩니다. 원본 API 응답을 보존하는 플러그인은 **Keep raw results**에서 **Latest**(기본) 또는 **Off**를 고를 수 있습니다([플러그인 원본 결과](properties.md#plugin-raw-results)).

저장 설정(API 키, 자체 서버 URL)이 필요한 플러그인은 접을 수 있는 **Settings (x/y set)** 블록을 표시합니다.

- **팩 내 공유:** 같은 팩에서 동일한 대상을 호출하는 플러그인들은 하나의 저장 키를 공유합니다(전송 대상 호스트와 공유 개수가 필드에 표시됨).
- **자체 호스팅 URL (`network_configurable`):** 요청이 전송될 호스트나 사용 불가 사유(예: 브라우저에서 `localhost` 외 `http://` 차단)를 표시합니다. 데스크탑에서 로컬·사내 서버를 쓰려면 **Trust … on this computer…**로 **Desktop Settings → Additional trusted origins**에 추가하세요.
- **저장 및 관리:** 키는 기기에 계정별로 분리 저장되며(데스크탑 OS 키체인, 브라우저 탭 한정; VINEYARD 서버 미전송) **Manage Keys & Secrets**(또는 **Settings → Keys & Secrets → Plugin keys**)에서 **Show**, **Set**, **Replace**, **Forget**, **Forget all…**로 관리합니다.

## 변경 사항 검토 {#reviewing-a-runs-changes}

플러그인은 그래프를 직접 변경하지 않습니다. 변경 사항이 스테이징되면 Tasks 행에 **needs review** 배지가 붙습니다(그래프 변경 없이 원본 결과만 보존한 실행은 검토 창 없이 바로 기록되며, 변동 없는 엣지 편집은 생략됨).

<figure class="vy-shot" markdown="span">
  ![변경 사항 검토 대화 상자](../assets/guide/review-changes.webp){ width="800" loading=lazy }
  <figcaption>한 실행의 검토 대화 상자: 스테이징된 노드·엣지, 선택 행의 속성, Apply (4) / Discard all.</figcaption>
</figure>

- **미리보기 및 필터:** 행을 클릭하면 적용 후 속성(엣지는 **Recorded with this link**, 이력 재열람 시 **Proposed by this change**)을 오른쪽에 표시합니다. **/**로 **Filter by keyword**로 바로 이동합니다.
- **의존성 및 중복 병합:** 노드를 체크 해제하면 그 노드에 의존하는 엣지도 자동 제외됩니다. 다른 검토 대기 실행의 노드를 참조하는 엣지는 선행 검토를 먼저 적용해야 합니다. 스테이징 이후 이미 프로젝트에 추가된 노드는 중복 생성 대신 기존 노드에 병합됩니다.
- **적용 또는 폐기:** **Apply (N)**(**⌘Enter** / **Ctrl+Enter**)로 선택한 행을 반영하거나 **Discard all**(AI 에이전트 제안 시 선택적 **Why reject?** 사유 입력)로 폐기합니다. **×**나 **Esc**로 닫아도 체크 상태와 거절 사유가 유지됩니다.
- **부분 적용:** 쓰기에 실패한 행은 오류 사유와 함께 남아 재시도할 수 있으며, 이후 **Discard all**을 누르면 남은 행만 버리고 이미 반영된 항목은 유지됩니다.
- **기기 내 7일 보관:** 검토 대기 실행(및 리로드·크래시·**Stop** 직전까지 스테이징된 작업)은 계정별 기기 스토리지에 7일간 보관되며 서버로 전송되지 않습니다. 적용 도중 페이지가 닫혔다면 다시 적용·폐기하기 전에 그래프 상태를 먼저 확인하세요.

## 진행률, 타임아웃 및 취소 {#progress-and-cancellation}

- Tasks에서 **Stop**을 누르면 플러그인에 정리를 요청(3초 유예 후 강제 종료)하며, 그때까지 스테이징된 변경 사항은 검토용으로 **유지**됩니다.
- **실패 및 타임아웃**(실행 예산 기본 10분·최대 60분, 요청당 기본 60초) 시에는 스테이징된 변경 사항이 폐기됩니다. 일부 요청이 타임아웃된 뒤 변경 0건으로 끝나면 노란 토스트에 무응답 호스트(*no answer from …*)가 표시되므로 "변경 없음"을 "확인 불가"로 해석하세요.
- AI 에이전트가 실행한 플러그인은 Tasks가 아니라 에이전트 대화 안의 변경 세트로 표시됩니다([AI 에이전트](ai-agent.md)).

## 참고 {#next-see-also}

- [작업 및 실행](tasks.md) · [AI 에이전트](ai-agent.md) · [Properties 패널](properties.md#plugin-raw-results)
