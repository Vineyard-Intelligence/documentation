# 플러그인 매니페스트 스키마

`plugin.schema.json`(`$id: https://vineyard.run/schemas/plugin.json`, JSON Schema draft 2020-12)의 필드별 레퍼런스입니다. 작성 가이드와 예제는 [플러그인 매니페스트 및 팩](../develop/plugin-manifest.md)을 참고하세요.

## 최상위 속성 {#top-level-properties}

`additionalProperties: false`. **필수:** `identifier`, `content_type`, `name`, `version`, `description`, `platforms`, `io`, `scopes`, `lifecycle`.

| 속성 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `identifier` | string | 예 | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}plugins\.[a-z0-9_]+$` | reverse-DNS ID (예: `run.vineyard.plugins.rdap_ip`). |
| `content_type` | string | 예 | `const: "vineyard:plugin"` | 문서 판별자. |
| `name` | string | 예 | 1–128자 | 표시 이름. |
| `version` | string | 예 | `^\d+\.\d+\.\d+(?:[-+].+)?$` | SemVer 문자열. |
| `description` | string | 예 | 1–1024자 | 간결한 설명(AI 에이전트에도 노출됨). |
| `author` | object | 아니오 | `{ name?, url?, contact? }` (`additionalProperties: false`) | 작성자 메타데이터(`url`은 `format: uri`). |
| `license` | string | 아니오 | — | SPDX 라이선스 ID (예: `MIT`). |
| `icon` | string | 아니오 | — | 마켓플레이스 상세 화면에 표시되는 [Lucide](https://lucide.dev/icons/) 아이콘 이름. |
| `thumbnail_url` | string | 아니오 | ≤512자, 저장소 상대 경로(선행 `/`, `.`, `..` 금지) | 카드 썸네일(예: `assets/thumbnail.png`). 고정된 커밋에서 해석됩니다. 1:1 PNG/WebP, 256×256 권장, ≤256 KB. 절대 URL은 거부됩니다. |
| `marketing_url` | string | 아니오 | `format: uri` | 랜딩 페이지 URL. 허용되지만 앱은 읽지 않습니다. |
| `latest_url` | string | 아니오 | `format: uri` | 허용되지만 읽지 않습니다. 업데이트 확인은 레지스트리 카탈로그의 `version`을 비교합니다([배포, 게시 및 업데이트](../develop/publishing.md#updates)). |
| `platforms` | object | 예 | [platforms](#platforms) 참고 | 플랫폼별 실행 설정. |
| `io` | object | 예 | [io](#io) 참고 | 소비/생성하는 Type Pack 엔티티 타입. |
| `params` | object | 아니오 | [params](#params) 참고 | 실행 전 폼의 JSON Schema. |
| `scopes` | object | 예 | [scopes](#scopes) 참고 | 선언된 권한(`ctx` 기능 범위). |
| `lifecycle` | object | 예 | [lifecycle](#lifecycle) 참고 | 작업 실행 메타데이터. |

## platforms {#platforms}

`additionalProperties: false`, `minProperties: 1`.

| 속성 | 타입 | 필수 | 허용 값 | 의미 |
|---|---|---|---|---|
| `primary` | string | 아니오 | `web`, `desktop` | `desktop`이면 데스크탑 전용(웹에서는 비활성 표시). `web`이거나 생략하면 양쪽에서 실행. |
| `web` | object | 아니오 | [platforms.web](#platformsweb) 참고 | 현재 호스트 실행에 필수(팩 멤버는 팩의 `platforms.web`을 상속 가능). |
| `desktop` | object | 아니오 | `{ runtime: "sandbox-js"|"native"|"subprocess", entry, fallback? }` | **보류 / 미사용.** 데스크탑 앱도 `platforms.web`으로 실행됩니다. |

### platforms.web {#platformsweb}

`additionalProperties: false`. **필수:** `runtime`, `entry`.

| 속성 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `runtime` | string | 예 | `sandbox-js`, `web-proxy` | 현재는 `sandbox-js`만 지원합니다(`web-proxy`는 보류). |
| `entry` | string | 예 | 저장소 상대 경로(`/`로 구분된 `[A-Za-z0-9._-]+`, `.`/`..` 금지) | 고정 커밋 내 모듈 경로(예: `dist/pack.mjs`). 절대 URL과 `inline`은 거부됩니다. |
| `proxy_endpoint` | string | 조건부 | `format: uri` | 보류된 `web-proxy`에서 필수. 유일한 `scopes.network` 항목과 일치해야 합니다. |
| `fallback` | string | 아니오 | `desktop`, `none` (기본 `none`) | 보류 / 미사용. |

## io {#io}

`additionalProperties: false`. **필수:** `consumes`, `produces`. `consumes`가 비어 있으면 노드별 액션이 아니라 전체 그래프 액션으로 표시됩니다.

| 속성 | 타입 | 필수 | 항목 | 의미 |
|---|---|---|---|---|
| `consumes` | array | 예 | [`typeRef`](#typeref) | 입력 노드 타입. |
| `produces` | array | 예 | [`typeRef`](#typeref) | 출력 노드 타입. |

### typeRef {#typeref}

`additionalProperties: false`. **필수:** `typepack`, `category`, `name`. 런타임에서 `Node.type`은 `"<category>.<name>"`입니다.

| 속성 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `typepack` | string | 예 | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}typepacks\.[a-z0-9]+(?:[._-][a-z0-9]+)*$` | 소유 Type Pack 식별자(아직 버전 고정 없음). |
| `category` | string | 예 | — | 타입 카테고리(예: `infrastructure`). |
| `name` | string | 예 | — | 타입 이름(예: `ip_address`). |
| `as` | string | 아니오 | — | 스키마에서 허용하지만 실행 폼은 아직 읽지 않습니다. |

## params {#params}

실행 전 폼을 정의하는 JSON Schema(draft 2020-12)이며, 제출된 값은 `ctx.params`로 전달됩니다(`additionalProperties` 허용).

| 속성 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `type` | string | 아니오 | `const: "object"` | 항상 객체 스키마. |
| `properties` | object | 아니오 | — | 필드 정의. `format: "file"`로 파일 드롭존을 렌더링합니다(다중 선택은 `type: "array"`, MIME 필터는 `accept`, 제한: 파일당 25 MB / 실행당 250 MB / 50개 — [플러그인 매니페스트 및 팩](../develop/plugin-manifest.md#params) 참고). |
| `required` | array | 아니오 | `string[]` | 필수 필드 이름 목록. |

!!! warning "params에 비밀값 금지"
    API 키나 자격 증명은 절대 `params`에 넣지 마세요. [`scopes.config`](scopes.md#config)에 `secret: true`로 선언하세요.

## scopes {#scopes}

`additionalProperties: false`. 모든 키는 선택 사항이며, 생략된 스코프의 `ctx` 멤버는 `undefined`입니다. 각 필드 상세와 동사별 `ctx` 매핑은 [스코프 레퍼런스](scopes.md)를 참고하세요.

| 속성 | 타입 | 의미 |
|---|---|---|
| `graph` | `string[]` (고유) | 노드/엣지 동사(`node:read|create|update|delete`, `edge:read|create|update|delete`). |
| `network` | `networkScope[]` | 고정 외부 엔드포인트(`{ endpoint, methods, purpose? }`). |
| `network_configurable` | `configurableNetworkScope[]` | 분석가가 URL을 입력하는 엔드포인트(`{ config_key, methods, purpose?, schemes? }`). |
| `web_probe` | `{ purpose? }` | **데스크탑 전용.** 익명 단일 요청 프로브(`ctx.net.probe`). |
| `services` | `("rdap"|"telegram")[]` | `ctx.service`로 이름 호출하는 VINEYARD 운영 서비스. |
| `config` | `configValue[]` | `ctx.config`로 노출되는 분석가 설정 및 비밀값. |

## lifecycle {#lifecycle}

`additionalProperties: false`. 모든 필드는 선택 사항입니다.

| 속성 | 타입 | 허용 값 / 기본값 | 호스트 지원 |
|---|---|---|---|
| `timeout_ms` | integer | 기본 10분(`600000`), 최대 60분(`3600000`) | **적용됨** (`plugin.schema.json`에는 미등재이나 선언 가능). [SDK 및 생명주기](../develop/sdk.md#lifecycle) 참고. |
| `long_running` | boolean | 기본 `false` | 허용, 미사용. |
| `controls` | `string[]` | `pause`, `resume`, `cancel`, `retry`, `progress` | 허용, 미사용(Tasks 패널은 Stop만 제공). |
| `progress` | string | `none`(기본), `determinate`, `indeterminate` | 허용, 미사용. |
| `persistence` | string | `ephemeral`(기본), `opt-in`, `always` | 허용, 미사용. |
| `states` | `string[]` | `queued`, `running`, `waiting`, `paused`, `cancelled`, `succeeded`, `failed` | 허용, 미사용. |

## 참고 {#next-see-also}

- [플러그인 매니페스트 및 팩](../develop/plugin-manifest.md) — 작성 가이드와 예제
- [스코프 레퍼런스](scopes.md) — 스코프 필드 및 `ctx` 매핑
- [SDK, `ctx` 및 생명주기](../develop/sdk.md) — 런타임 API와 자격 증명 헤더
- [레지스트리 엔트리 스키마](registry-schema.md) — 배포 카탈로그 인덱싱 규칙
