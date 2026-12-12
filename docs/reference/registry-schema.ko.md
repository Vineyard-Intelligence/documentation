# 레지스트리 엔트리 스키마

`community-pluginpacks.json`, `community-typepacks.json`, `community-skillpacks.json`의 카탈로그 행 스키마입니다(세 스키마 모두 `additionalProperties: false`). 각 행은 `repo@ref/path`를 가리키는 메타데이터 전용 포인터이며, 실제 문서와 번들은 작성자 저장소에 있습니다. 제출 절차, CI 규칙, 샘플 JSON은 [배포, 게시 및 업데이트](../develop/publishing.md)를 참고하세요.

정식 스키마:
[`registry-plugin-entry.schema.json`](https://registry.vineyard.run/schemas/registry-plugin-entry.schema.json) ·
[`registry-typepack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-typepack-entry.schema.json) ·
[`registry-skillpack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-skillpack-entry.schema.json)

## 공통 필드 {#common-fields}

세 종류의 엔트리에 공통 적용됩니다. **필수:** `identifier`, `content_type`, `name`, `author`, `summary`, `repo`, `ref`, `path`.

| 필드 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `identifier` | string | 예 | 고정 문서와 일치하는 reverse-DNS 기본 키(`plugins\|pluginpacks`, `typepacks`, `skillpacks`). 세 카탈로그 전체에서 고유. |
| `content_type` | string | 예 | `vineyard:plugin` / `vineyard:pluginpack`, `vineyard:typepack`, 또는 `vineyard:skillpack`. |
| `name` | string | 예 | 표시 이름(1–128자). |
| `author` | string | 예 | 작성자 핸들(`verified-authors.json` 및 저장소 소유자 GitHub ID와 대조). |
| `summary` | string | 예 | 한 줄 카드 요약(≤250자). 고정 문서의 `summary`와 정확히 일치해야 함. |
| `repo` | string | 예 | GitHub `owner/name`. |
| `ref` | string | 예 | `repo`의 브랜치나 태그에 포함된 **불변 커밋 SHA**(40자리 또는 64자리 16진수). 태그와 브랜치는 거부됩니다. |
| `path` | string | 예 | `repo@ref` 내 매니페스트/팩 JSON 경로. |
| `version` | string | 아니오 | 고정 문서 `version`의 SemVer 미러. |
| `thumbnail_url` | string | 아니오 | 카드 썸네일. Plugin Pack은 `repo@ref` 기준 저장소 상대 경로여야 하며, Type/Skill Pack 스키마는 URI 문자열을 허용합니다. |
| `verified` | boolean | 아니오 | **CI 설정**(`default: false`): `identifier` 네임스페이스, `author`, 저장소 소유자 `github.id`가 모두 `verified-authors.json`과 일치할 때만 `true`. |
| `status` | object | 아니오 | 목록 해제된 팩에만 존재: `{ state: "deprecated" \| "withdrawn", reason, since, replacement? }`. [팩 내리기](../develop/publishing.md#taking-a-pack-down) 참고. |

!!! info "파생 필드와 선언 필드"
    아래 **파생(CI)** 필드는 CI가 고정 문서에서 재계산해 불일치 시 거부합니다. `categories`와 `applies_to`는 CI가 재계산하지 않으므로 문서에서 직접 복사하세요. `typepacks`와 `requires`는 작성자가 선언하며 카탈로그 존재 여부를 CI가 검증합니다.

## 플러그인 엔트리 고유 필드 {#plugin-entry}

`community-pluginpacks.json` 행의 추가 필드입니다.

| 필드 | 타입 | 의미 |
|---|---|---|
| `platforms` | `string[]` | **파생(CI):** `platforms`에 선언된 키(`web`, `desktop`, `primary` 제외). |
| `scopes_summary` | object | **파생(CI):** `{ network, graph_write, secret_config }` 불리언(`network`는 `network`, `network_configurable`, `web_probe` 포함). |
| `plugin_count` | integer ≥1 | **파생(CI):** 팩에 포함된 플러그인 수(단일 플러그인은 `1` 또는 생략). |
| `desktop_only` | `"all" \| "some"` | **파생(CI):** 데스크탑 전용 멤버가 없으면 생략. |
| `icon` | string | **파생(CI):** 매니페스트 `icon`이 kebab-case [lucide](https://lucide.dev/icons/) 이름일 때 설정. |
| `services` | `("rdap" \| "telegram")[]` | **파생(CI):** `ctx.service`로 호출하는 VINEYARD 서비스 목록. |
| `typepacks` | `string[]` | **선언:** `io.consumes`/`io.produces`가 참조하는 Type Pack 식별자(동반 설치 제안에 사용). |

## Type Pack 엔트리 고유 필드 {#type-pack-entry}

`community-typepacks.json` 행의 추가 필드입니다.

| 필드 | 타입 | 의미 |
|---|---|---|
| `categories` | `string[]` | 고유 `types[].category` 값(`^[a-z][a-z0-9_]*$`, 마켓플레이스 필터용). CI가 재계산하지 않으므로 문서에서 복사. |
| `type_count` | integer ≥1 | **파생(CI):** `types.length`. |
| `icon` | string | **파생(CI):** 첫 번째 타입의 `icon`이 kebab-case lucide 이름일 때 설정. |

## Skill Pack 엔트리 고유 필드 {#skill-pack-entry}

`community-skillpacks.json` 행의 추가 필드입니다.

| 필드 | 타입 | 의미 |
|---|---|---|
| `applies_to` | `string[]` | 플레이북 대상 노드 타입(`category.name`). CI가 재계산하지 않으므로 문서에서 복사. |
| `section_count` | integer ≥0 | **파생(CI):** `sections.length`. |
| `requires` | `string[]` | **선언:** 플레이북이 사용하는 활성 Plugin Pack 식별자(동반 설치 제안에 사용). |

## 참고 {#next-see-also}

- [배포, 게시 및 업데이트](../develop/publishing.md) — PR 절차, CI 검증, 샘플 엔트리 JSON
- [플러그인 매니페스트 스키마](plugin-schema.md) · [Type Pack 스키마](typepack-schema.md) · [스코프 레퍼런스](scopes.md)
