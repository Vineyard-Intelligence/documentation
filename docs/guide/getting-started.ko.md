# 시작하기

첫 프로젝트를 만들고, 마켓플레이스에서 **Type Pack**과 **Plugin Pack**을 설치한 뒤, 그래프에서 플러그인을 실행하는 과정을 안내합니다.

## 1. 앱 열기 {#1-open-the-app}

브라우저에서 [app.vineyard.run](https://app.vineyard.run)을 열거나 [데스크탑 앱](desktop.md)을 실행하세요. 로그인하면 대시보드(최근 프로젝트, 공동작업자 변경 내역, 전체 프로젝트 엔티티 검색)가 열립니다. 데스크탑 앱은 계정 없이 [로컬 모드](modes.md)로도 사용할 수 있습니다.

## 2. 프로젝트 만들기 {#2-open-or-create-a-project}

**New project**를 누르고 이름(팀 공유 시 조직 선택)을 입력한 뒤 **Create project**를 클릭하면 캔버스가 열립니다.

!!! note "팩은 프로젝트에 설치됩니다"
    팩은 계정이 아니라 **프로젝트** 단위로 설치되므로 모든 공동작업자가 동일한 타입과 도구를 공유합니다. 설치·업데이트·제거는 프로젝트 소유자만 할 수 있습니다.

## 3. 작업 공간 둘러보기 {#3-meet-the-canvas}

<figure class="vy-shot" markdown="span">
  ![프로젝트 작업 공간](../assets/guide/workspace.webp){ width="800" loading=lazy }
  <figcaption>프로젝트 작업 공간: 1 메뉴 바, 2 Types, 3 캔버스 툴바, 4 줌 컨트롤, 5 미니맵, 6 Messages, 7 Properties, 8 Tasks.</figcaption>
</figure>

새 프로젝트의 빈 캔버스에는 **Open Marketplace**로 이어지는 온보딩 카드가 표시되며, 팩을 설치하면 **Types**에서 수동 노드 추가, **Paste indicators**로 일괄 지표 추출, 또는 **AI Agent**로 바로 시작할 수 있습니다. 모든 패널은 **×** 버튼이나 **View** 메뉴에서 닫고 다시 열 수 있습니다([캔버스](canvas.md#panes)).

## 4. Type Pack 설치 {#5-add-a-type-pack-entity-types}

**Project → Add from Marketplace…**에서 **Type packs**로 전환해 **Infrastructure**를 설치하세요. Type Pack은 노드의 엔티티 타입(`infrastructure.ip_address`, `infrastructure.domain` 등)을 정의합니다. Plugin Pack을 설치할 때 필요한 Type Pack이 자동으로 동반 설치되기도 합니다.

## 5. Plugin Pack 설치 {#6-install-a-plugin}

마켓플레이스에서 Plugin Pack(예: 연습용 무네트워크 팩 **Chaos Reference Pack** 또는 DNS/WHOIS 조회용 **Domain Recon**)을 고르세요. 승인 대화 상자에서 요청 권한을 확인하고 **Install**을 누릅니다([둘러보기 및 설치](installing.md)).

## 6. 플러그인 실행 및 변경 사항 검토 {#7-run-it}

1. 노드를 우클릭 → **Run plugins…**을 선택합니다(전체 그래프 플러그인은 툴바의 ▶ 버튼 또는 **Run ▸ Run plugins…**).
2. 원하는 플러그인을 체크하고 필수 파라미터를 입력한 뒤 **Run**을 누릅니다.
3. **Tasks** 패널에서 진행 상황을 확인합니다. 플러그인은 그래프를 직접 수정하지 않으며, 변경 사항이 스테이징되면 배지가 **needs review**로 바뀝니다.
4. 행을 클릭해 검토 대화 상자를 열고 원치 않는 항목을 해제한 뒤 **Apply**(또는 **Discard all**)를 누릅니다.

<figure class="vy-shot">
  <video src="../../assets/guide/run-plugin.mp4" poster="../../assets/guide/run-plugin.webp" width="1280" height="800" muted loop playsinline controls preload="none" aria-label="예시: example.com을 우클릭하고 Run plugins…를 선택해 DNS Lookup (A Record)을 체크한 뒤 Run을 누릅니다. Tasks에서 needs review를 클릭하고 Apply를 누르면 두 IP 주소 노드가 그래프에 추가됩니다."></video>
  <figcaption>example.com 우클릭 → Run plugins… → DNS Lookup (A Record) 체크 → Run → Tasks의 needs review 클릭 → Apply.</figcaption>
</figure>

실행 자체는 일시적이며 **Apply**로 승인한 변경 사항만 프로젝트에 저장됩니다.

## 다음 단계 {#next-see-also}

- [캔버스](canvas.md) · [Properties 패널](properties.md) · [플러그인 실행](running-plugins.md)
- [AI 에이전트](ai-agent.md) · [조사 레시피](recipes/index.md)
