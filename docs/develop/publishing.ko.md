# 배포, 게시 및 업데이트

팩 콘텐츠는 작성자의 GitHub 저장소에 있고, `Vineyard-Intelligence/registry`에는 메타데이터 포인터와 SHA-256 다이제스트만 저장됩니다. Plugin·Type·Skill Pack의 게시와 업데이트 모두 단일 파일 PR로 이루어집니다.

## 배포 방식 {#distribution}

| `Vineyard-Intelligence/registry` 경로 | 역할 |
|---|---|
| `packs/<identifier>.json` | **PR에서 추가·수정하는 유일한 파일.** 팩당 포인터 1개. |
| `registry/community-{plugin,type,skill}packs.json` | 마켓플레이스가 읽는 **CI 자동 생성** 카탈로그 — 수동 편집 금지. |
| `registry/approved-{plugin,type,skill}packs.json` | **CI 자동 생성** 승인 목록(`repo@ref/path` + 문서 및 플러그인 코드 `bundle_sha256`). |
| `verified-authors.json` | 운영자가 관리하는 인증 네임스페이스·작성자 핸들·저장소 소유자 `github.id` 매핑. |

### 단일 자체 완결 번들 (`platforms.web.entry`) {#one-file}

Plugin Pack의 `platforms.web.entry`는 고정 커밋 내부의 저장소 상대 경로여야 합니다(예: `dist/pack.mjs`, 세그먼트 `[A-Za-z0-9._-]+`, `.`/`..`·절대 URL·`inline` 금지). 호스트가 검증된 바이트를 `blob:` URL로 워커에 넘기므로, 외부 `import`·`import.meta.url` 에셋 조회·WebAssembly·`eval`·`new Function`이 없는 **단일 자체 완결 ESM 파일**이어야 합니다.

### 무결성 검증 {#verification}

클라이언트는 프로젝트를 열 때(플러그인 코드는 매 실행마다) `https://cdn.jsdelivr.net/gh/{repo}@{ref}/{path}`에서 콘텐츠를 내려받습니다. 로드 전에 `repo@ref/path`가 `registry/approved-*.json`에 있고 바이트가 GitHub 기준으로 기록된 SHA-256과 일치하는지 검증합니다(CI가 GitHub와 jsDelivr 바이트 일치를 확인). 레지스트리에 연결할 수 없으면 기기에 캐시된 이전 다이제스트로 대조합니다. 배포 앱은 `https://cdn.jsdelivr.net/gh/`에서만 플러그인 코드를 실행합니다.

## 제출 절차 {#submission-workflow}

1. 본인 GitHub 저장소(`owner/name`)에 릴리스를 푸시하고 태그를 붙입니다(목록에 있는 동안 해당 브랜치·태그 유지, 히스토리 재작성 금지).
2. `Vineyard-Intelligence/registry`를 포크하고 커밋 SHA를 확인합니다(`python scripts/resolve_ref.py owner/repo <tag>`).
3. `packs/<identifier>.json`을 추가합니다(파일명은 `identifier`와 일치, `ref`는 40자리 또는 64자리 커밋 SHA).
4. PR을 열면 `.github/workflows/validate.yml` CI 검증(필수)과 수동 리뷰 후 병합됩니다.
5. 병합 시 CI가 `registry/*.json`을 재생성하며 다음 카탈로그 조회부터 마켓플레이스에 노출됩니다.

## 팩의 한 줄 요약과 상세 페이지 {#pack-page}

게시되는 모든 팩(Plugin·Type·Skill Pack)은 팩 수준에서 아래 두 필드가 모두 필수입니다.

| 필드 | 제한 | 노출 위치 |
|---|---|---|
| `summary` | ≤250자, 한 줄 | 마켓플레이스 카드, 선택기, AI 에이전트 목록(레지스트리 엔트리와 정확히 일치). |
| `description` | ≤16,000자, Markdown | 마켓플레이스 상세 서랍(및 에이전트의 `list_plugins(pack_id)` 요청 시 조회; Skill Pack은 에이전트에 전송 안 함). |

마켓플레이스는 `description`을 안전하게 렌더링합니다(이미지 로드 안 함, 링크 클릭 불가, 원시 HTML 제거). 단독 `vineyard:plugin`은 두 필드를 함께 담을 수 없으므로 플러그인 1개라도 1멤버 `vineyard:pluginpack`으로 게시하세요.

## CI 검증 항목 {#what-ci-enforces}

모든 항목은 병합 차단(blocking) 검사입니다.

- **엔트리 및 작성자:** 파일명과 `identifier` 일치, [레지스트리 스키마](../reference/registry-schema.md) 통과, `typepacks`·`requires`가 활성 카탈로그 팩(또는 같은 PR에 추가된 팩)을 참조, 인증 네임스페이스·작성자명은 `verified-authors.json`의 `owner.id == github.id` 일치(`verified`는 CI가 설정).
- **불변 고정(`ref`):** `repo`의 브랜치나 태그에 포함된 40/64자리 커밋 SHA(태그·브랜치·포크 전용/고아 커밋 거부).
- **고정 문서 일치:** `identifier`, `content_type`, `version`, `summary`가 엔트리와 일치; `summary`(≤250자)·`description`(≤16,000자) 형식 충족; Plugin Pack ID는 `<ns>.pluginpacks.<name>` / `<ns>.plugins.<name>` 형식이며 내부 예약 ID(`run.vineyard.agent`, `.merge`, `.retest`, `.value`) 금지.
- **파생 필드:** `scopes_summary`, `platforms`, `services`, `plugin_count`, `desktop_only`, `icon`, `section_count`, `type_count`를 CI가 재계산해 불일치 시 거부(`categories`·`applies_to`는 직접 동기화).
- **플러그인 번들 및 스코프:** `platforms.web.entry`가 커밋 내에 존재하고 내보낸 `version`/`license`가 매니페스트와 일치, GitHub·jsDelivr 바이트 일치, 모든 `network_configurable` 항목이 같은 플러그인의 `type: "url"` 설정 키와 유효한 대문자 `methods`·`https`/`http` `schemes` 사용.
- **타입 그래프:** 플러그인 `io`의 모든 `typeRef`가 `typepacks`에 명시된 게시 Type Pack에 존재. Type Pack은 카탈로그 내 고유 `category.name`, 스칼라 `identity_properties`, 유효한 `normalize` 조합(`hostname`/`ip`/`cidr`에만 `case_insensitive: true`), 식별 키 밖 스칼라 `duplicate_key` 충족.

### 수동 리뷰 {#what-a-human-weighs}

리뷰어는 요청 스코프의 적절성, 파괴적 동사(`node:delete`/`edge:delete`), `node:read`+`network` 데이터 유출 경로, `network_configurable` 흐름, `params`에 잘못 들어간 비밀값, 미지원 데스크탑 런타임(`native`/`subprocess`)을 검토합니다. 빠른 리뷰를 위해 압축(minify) 전용 번들 대신 읽기 가능한 코드를 제공하세요.

## 샘플 제출 {#sample-submissions}

=== "Plugin Pack (`packs/run.vineyard.pluginpacks.chaos.json`)"

    ```json
    {
      "identifier": "run.vineyard.pluginpacks.chaos",
      "content_type": "vineyard:pluginpack",
      "name": "Chaos Reference Pack",
      "author": "VINEYARD",
      "summary": "Six graph-manipulation plugins for demos and validation.",
      "repo": "Vineyard-Intelligence/pluginpack-chaos",
      "ref": "024c36cf17011abb4a7fc6004ced208751c13473",
      "path": "plugins/chaos-pack.manifest.json",
      "version": "1.0.3",
      "platforms": ["web"],
      "scopes_summary": { "network": false, "graph_write": true, "secret_config": false },
      "plugin_count": 6,
      "icon": "boxes",
      "typepacks": []
    }
    ```

=== "Type Pack (`packs/run.vineyard.typepacks.infrastructure.json`)"

    ```json
    {
      "identifier": "run.vineyard.typepacks.infrastructure",
      "content_type": "vineyard:typepack",
      "name": "Infrastructure",
      "author": "VINEYARD",
      "summary": "Network-infrastructure and web OSINT entities and their relationships.",
      "repo": "Vineyard-Intelligence/typepack-basic",
      "ref": "721e3fdab2bdcace019cd9329b47b1014d8acdbb",
      "path": "typepacks/infrastructure.json",
      "version": "4.0.0",
      "categories": ["infrastructure", "web"],
      "type_count": 15,
      "icon": "network"
    }
    ```

Skill Pack 엔트리 예제는 [Skill Pack 개발](skillpacks.md#publishing-to-the-registry)을 참고하세요.

## 업데이트 {#updates}

세 종류의 팩 모두 동일하게 업데이트합니다. `packs/<identifier>.json`에서 새 커밋 `ref`와 **더 높은 SemVer `version`**으로 수정하세요.

- 프로젝트는 `{ identifier, url, version }`을 저장하고 설치된 `version`을 카탈로그 `version`과 SemVer로 비교합니다(`version`을 올리지 않고 `ref`만 바꾸면 업데이트로 제안되지 않으며 `latest_url`은 무시됨).
- **Update**를 클릭하면 승인 대화 상자가 열리며 추가된 권한은 **New**로, 새로 필요한 의존 팩은 **Also installs**로 표시됩니다(의존 팩이 없거나 철회된 경우 업데이트 거부).
- 프로젝트 자체 커스텀 Skill Pack은 프로젝트에 저장되므로 레지스트리 업데이트를 받지 않습니다.

## 팩 내리기 {#taking-a-pack-down}

활성 팩의 행을 삭제하지 마세요(기존 프로젝트가 조용히 계속 로드합니다). 대신 `status` 블록을 추가합니다.

```json
"status": {
  "state": "deprecated",
  "reason": "Unmaintained since the upstream API shut down.",
  "since": "2026-08-09",
  "replacement": "com.acme.pluginpacks.recon"
}
```

| 상태 | 마켓플레이스 | 이미 설치한 프로젝트 |
|---|---|---|
| `deprecated` | 배지 표시, 탐색·설치 가능(고정 검증 유지) | 정상 로드, 프로젝트 열 때마다 `reason` 1회 안내 |
| `withdrawn` | 탐색 숨김, 설치·업데이트 거부(운영자 전용) | **로드 거부**, 대신 `reason` 표시 |

내리기 전에 이 팩에 의존하는(`requires`/`typepacks`) 다른 팩을 같은 PR에서 수정하거나 함께 내리세요. 행 자체를 삭제하는 것은 아무도 설치하지 않은 오등록·중복 항목에 한합니다.

## 참고 {#next-see-also}

- [레지스트리 엔트리 스키마](../reference/registry-schema.md) · [스코프 레퍼런스](../reference/scopes.md) · [마켓플레이스](../marketplace.md)
