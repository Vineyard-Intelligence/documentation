# 둘러보기 및 설치

마켓플레이스는 `registry.vineyard.run`에서 불러오는 정적 카탈로그입니다. 검색·필터·정렬이 모두 브라우저에서 실행되며 서버 조회나 텔레메트리가 없습니다.

## 마켓플레이스 탐색 {#browsing-the-marketplace}

- **이 사이트의 [마켓플레이스 페이지](../marketplace.md):** 계정 없이 볼 수 있는 공개 읽기 전용 브라우저.
- **앱 내 마켓플레이스** (**Project → Add from Marketplace…**): 설치·업데이트·제거를 바로 수행(프로젝트 소유자 권한 필요; 프로젝트 밖에서는 탐색 전용).

<figure class="vy-shot" markdown="span">
  ![프로젝트 안의 마켓플레이스](../assets/guide/marketplace.webp){ width="800" loading=lazy }
  <figcaption>프로젝트에서 연 마켓플레이스: 종류 토글, Installed / Updates available 전환, 카드별 Install 버튼.</figcaption>
</figure>

검색어(이름·작성자·설명·식별자·카테고리/타입), 팩 종류(**All / Plugin packs / Type packs / Skill packs**), **Verified only**, 프로젝트 내 상태(**All / Installed / Updates available**)로 필터링할 수 있습니다.

### 카드와 상세 서랍 읽기 {#reading-a-card}

각 카드에는 *작성자 · 종류 · 개수 · 버전*(레지스트리 인증 시 `✓`)과 요구 사항 칩이 표시됩니다.

- **Plugin Pack:** `Desktop only` / `Some desktop only`, `API key`, `Vineyard service`(로컬 모드에서는 `Account required`).
- **Skill Pack:** `Needs N plugins`.
- **Type Pack:** 칩 없음.

<figure class="vy-shot" markdown="span">
  ![마켓플레이스 카드](../assets/guide/marketplace-card.webp){ width="434" loading=lazy }
  <figcaption>Plugin Pack 카드: 이름 아래 메타 줄(작성자 · 종류 · 개수 · 버전)과 Some desktop only 칩.</figcaption>
</figure>

카드를 클릭하면 **상세 서랍**이 열려 포함된 플러그인 목록, 입출력 타입, 저장소 링크, 쉬운 말로 풀어쓴 **Permissions** 요약을 보여줍니다.

<figure class="vy-shot" markdown="span">
  ![마켓플레이스 상세 서랍](../assets/guide/marketplace-drawer.webp){ width="657" loading=lazy }
  <figcaption>상세 서랍은 각 플러그인이 받고 생성하는 타입과 허용 권한을 나열합니다.</figcaption>
</figure>

!!! note "인증 마크 `✓`의 의미"
    인증 `✓`는 레지스트리가 확인한 *작성자 신원*을 뜻하며 안전성이나 품질 보증이 아닙니다. 설치 전에 항상 권한을 직접 확인하세요.

## 팩 설치 {#installing}

팩은 **프로젝트**에 설치되어 모든 공동작업자가 공유하며, 프로젝트를 열 때마다 작성자 저장소의 고정 커밋에서 로드됩니다. 프로젝트 소유자만 설치 구성을 바꿀 수 있습니다.

1. 카드에서 **Install**을 눌러 **승인 대화 상자**에서 권한과 동반 설치 항목을 확인한 뒤 확정합니다.
2. **의존성 자동 동반 설치:** Plugin Pack 설치 시 필요한 Type Pack이 함께 설치되며, Skill Pack 설치 시 필요한 Plugin Pack과 그 Type Pack까지 함께 추가됩니다(이미 설치된 팩은 건너뜀).
3. **일괄 설치:** 인증된 작성자의 카드를 여러 개 체크하거나 **Select all verified**를 눌러 **Install N selected**로 한 번에 설치할 수 있습니다. 미인증 팩(또는 미인증 의존성을 포함한 팩)은 개별 승인 대화 상자를 거칩니다.

<figure class="vy-shot" markdown="span">
  ![설치 승인 대화 상자](../assets/guide/install-approval.webp){ width="565" loading=lazy }
  <figcaption>Domain Recon 설치 승인 대화 상자: 권한별 설명과 각 네트워크 권한의 사유를 표시합니다.</figcaption>
</figure>

## 업데이트 및 제거 {#installing-into-a-project}

설치된 팩은 업데이트하기 전까지 해당 버전에 고정됩니다. 카탈로그에 더 높은 SemVer 버전이 올라오면 카드에 **Update**, 상단에 **Update all**이 표시됩니다.

- **일괄 업데이트 (`Update all`):** **Update together**(인증 작성자·신규 권한 없음·제거된 타입 없음)와 **Review separately**(미인증 작성자/의존성·신규 권한·제거/중단된 타입·누락/철회된 의존성 — 각 **Review** 버튼으로 개별 검토)로 자동 분리됩니다.
- **승인 및 호환성 경고:** 개별 업데이트는 추가된 권한을 **New**로, 새 의존 팩을 **Also installs**로 표시합니다. Type Pack 업데이트가 프로젝트 노드나 플러그인이 사용 중인 타입을 제거하거나(또는 Plugin Pack이 기존 노드 타입 입력을 중단할 때) 영향받는 개수를 보여주고 버튼이 **Update anyway**로 바뀝니다(기존 노드는 자동 변환되지 않음).
- **제거:** 팩을 열고 **Installed — click to remove**를 클릭합니다(사용 중인 Type Pack이면 영향받는 노드 수를 먼저 경고).
- **은퇴된 팩:** **Deprecated**(안내와 함께 설치 가능) 또는 **Withdrawn**(설치 불가; 이미 설치한 프로젝트에서만 제거할 수 있도록 표시) 배지가 붙습니다.

## 참고 {#next-see-also}

- [플러그인 실행](running-plugins.md) · [Type Pack 사용하기](typepacks.md) · [Skill Pack 사용하기](skillpacks.md)
