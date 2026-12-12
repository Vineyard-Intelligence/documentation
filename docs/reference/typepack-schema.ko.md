# Type Pack 스키마

`typepack.schema.json`(`$id: https://vineyard.run/schemas/typepack.json`, JSON Schema draft 2020-12)의 필드별 레퍼런스입니다. 작성 가이드와 예제는 [Type Pack 개발](../develop/typepacks.md)을 참고하세요.

## 최상위 객체 {#top-level-object}

`additionalProperties: false`. **필수:** `identifier`, `name`, `content_type`, `version`, `summary`, `description`, `types`.

| 필드 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `identifier` | string | 예 | `^(?:[a-z0-9]+(?:-[a-z0-9]+)*\.){2,}typepacks\.[a-z0-9]+(?:[._-][a-z0-9]+)*$` | reverse-DNS ID (예: `run.vineyard.typepacks.infrastructure`). |
| `content_type` | string | 예 | `const: "vineyard:typepack"` | 문서 판별자. |
| `name` | string | 예 | 1–128자 | 표시 이름. |
| `version` | string | 예 | `^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$` | 콘텐츠 SemVer (MAJOR = 호환 깨지는 타입 변경). |
| `summary` | string | 예 | 1–250자, 한 줄 | 카드 요약 한 줄([배포, 게시 및 업데이트](../develop/publishing.md#pack-page)). |
| `description` | string | 예 | 1–16,000자 | Markdown 팩 상세 페이지. |
| `authors` | object[] | 아니오 | `{ name, email?, url? }` (`additionalProperties: false`) | 작성자 목록(`name` 필수). |
| `license` | string | 아니오 | — | SPDX 표현식(예: `Apache-2.0`). |
| `marketing_url` | string | 아니오 | `format: uri` | 랜딩 페이지 URL. |
| `thumbnail_url` | string | 아니오 | `format: uri` | 카드 아이콘 / 썸네일. |
| `types` | [`entityType`](#entity-type-types)[] | 예 | `minItems: 1` | 노드 엔티티 타입 정의. |

`identifierSegment`(`category`, `name`, 속성 키에 공통 적용): `^[a-z][a-z0-9_]*$`, 최대 31자.

## 엔티티 타입 (`types[]`) {#entity-type-types}

`additionalProperties: false`. **필수:** `category`, `name`, `label_property`, `properties`. `Node.type`에 저장되는 정규화 타입 ID는 `<category>.<name>`입니다.

| 필드 | 타입 | 필수 | 제약 조건 | 의미 |
|---|---|---|---|---|
| `category` | identifierSegment | 예 | snake_case, ≤31 | 그룹 네임스페이스(예: `infrastructure`). |
| `name` | identifierSegment | 예 | snake_case, ≤31 | 카테고리 내 타입 이름(예: `ip_address`). |
| `display_name` | string | 아니오 | — | 표시용 이름. |
| `description` | string | 아니오 | — | 타입 설명. |
| `label_property` | string | 예 | `properties` 내 필수(non-optional) 키 | 기본 표시 라벨 속성. |
| `icon` | string | 아니오 | URI → [lucide](https://lucide.dev/icons/) kebab-case 이름 → 글리프/이모지 | 노드 아이콘. 생략 시 색상만 표시. |
| `color` | string | 아니오 | `^#[0-9a-fA-F]{6}$` | 노드 색상. 생략 시 `category.name`에서 결정론적 색상 도출. |
| `properties` | object | 예 | `minProperties: 1`; 값은 [`property`](#property-object) | 속성 키 → 스키마 맵. |
| `identity_properties` | `string[]` | 아니오 | `minItems: 1`, 고유; `properties` 내 키 | 중복 판별용 식별 키 목록. 기본값은 `[label_property]`. |
| `label_template` | string | 아니오 | `properties` 키를 참조하는 `{key}` 템플릿 | 복합 표시 라벨(예: `"{username} · {platform}"`). 참조 필드가 비어 있으면 `label_property`로 폴백. 표시 전용. |

## 속성 객체 {#property-object}

`additionalProperties: false`. **필수:** `type`.

| 필드 | 타입 | 필수 | 제약 조건 / 기본값 | 의미 |
|---|---|---|---|---|
| `type` | enum | 예 | [속성 `type` 열거형](#property-type-enum) 참고 | 논리 속성 타입. |
| `description` | string | 아니오 | — | 속성 설명. |
| `optional` | boolean | 아니오 | 기본 `false` | 모든 속성에 명시하세요. 노드 생성 시 `"optional": false`가 명시된 경우에만 누락을 거부합니다. |
| `case_insensitive` | boolean | 아니오 | 기본 `false` | 중복 판별 시 대소문자 무시(저장과 표시는 원문 유지). `normalize: crypto_address`, `hex`, `url`과는 함께 쓸 수 없으며, `hostname`/`ip`/`cidr`에는 구버전 폴백용으로 함께 지정합니다. |
| `normalize` | enum | 아니오 | `crypto_address`, `hex`, `hostname`, `ip`, `cidr`, `url` | 명명된 중복 판별 정규화 규칙([`normalize` 규칙](#normalize-rules) 참고). |
| `duplicate_key` | boolean | 아니오 | 기본 `false`; 식별 키 밖 스칼라 속성 | 보조 정규화 필드(예: 전화번호의 `e164`). 값이 같으면 자동 병합하지 않고 중복 후보로 보고합니다. |
| `default` | any | 아니오 | — | 허용되지만 앱은 적용하지 않습니다. |
| `validator` | object | 아니오 | [validator](#validator-object) 참고 | 유효성 검증 제약. |
| `enum` | array | 조건부 | `minItems: 1`; `string\|number\|boolean` | **`type: "enum"`일 때 필수.** |
| `reference` | object | 조건부 | `{ target: string }` (`category.name` 또는 `*`) | **`type: "reference"`일 때 필수.** |

### `normalize` 규칙 {#normalize-rules}

저장과 표시는 항상 원문을 유지하며, 아래 규칙은 중복 판별 비교(및 에이전트의 `common_ground`/`aggregate_values` — 설치된 타입 전반에서 속성 이름으로 매칭되므로 의미가 일관된 속성 이름에만 선언)에만 적용됩니다.

| 규칙 | 비교 정규화 방식 |
|---|---|
| `hostname` | 소문자화, 끝점(`.`) 1개 제거, IDNA UTS #46 punycode 변환(IPv4로 재해석하지 않음). |
| `ip` | IPv6는 RFC 5952 형식(IPv4-mapped는 점 표기 유지). 0으로 채운 IPv4는 선행 0 옥텟이 모두 `000`–`007`일 때만 축약(`010` 등 8진수 모호성 방지). |
| `cidr` | 주소는 `ip` 규칙대로 정규화하고 프리픽스 길이 유지(호스트 비트 미제거). |
| `url` | `http`/`https`/`ftp`/`ws`/`wss`: 스킴·호스트 소문자화, 호스트 punycode 및 끝점 제거, 기본 포트 제거, `.`/`..` 해석, RFC 3986 퍼센트 인코딩 통일. 경로·쿼리·프래그먼트 대소문자 유지. |
| `crypto_address` | `0x`+40 hex(EIP-55), 체크섬 유효한 bech32/bech32m(`bc`, `tb`, `bcrt`, `ltc`, `tltc`, `btg`, `bnb`, `addr`, `addr_test`, `stake`, `stake_test`), TON raw `<wc>:<64 hex>`, CashAddr 페이로드를 소문자화. Base58 등 나머지는 원문 그대로 비교하며 재인코딩하지 않음. |
| `hex` | 64자리 16진수 해시(`0x` 유무 무관) → `0x` 제거 후 소문자화. |

### 속성 `type` 열거형 {#property-type-enum}

`string`(한 줄) · `text`(여러 줄) · `number` · `integer` · `boolean` · `date` · `datetime` · `enum`(`enum[]` 필수) · `url` · `ip` · `hash` · `email` · `reference`(`reference.target` 필수) · `array` · `object`.

!!! warning "비밀값 타입 없음"
    `secret`과 `credential`은 의도적으로 제외되어 있습니다. API 키나 비밀번호를 노드/엣지 속성에 저장하지 마세요.

### `validator` 객체 {#validator-object}

`additionalProperties: false`. 모든 필드는 선택 사항입니다.

| 필드 | 타입 | 의미 |
|---|---|---|
| `regex` | string | 암묵적 앵커 없는 ECMAScript 정규식(전체 일치는 `^…$` 사용). 선형 시간으로 평가되며, 4,096자 초과 값이나 미지원/복잡 패턴(전후방 탐색, 역참조, 2,000자 초과, 32중첩 그룹 초과, 2,000상태 초과)은 검사를 건너뜁니다. |
| `min`, `max` | number | 숫자 범위(적용됨). |
| `min_length`, `max_length` | integer ≥0 | 문자열 길이 힌트(앱에서 검사하지 않음). |
| `format` | string | 형식 힌트(`ipv4`, `sha256` 등, 앱에서 검사하지 않음). |

## 교차 필드 규칙 {#validation-notes}

- `label_property`는 `properties`에 존재하고 non-optional이어야 하며, `enum`과 `reference`는 해당 타입에서 필수입니다(작성 규칙이며 JSON Schema 검증기가 강제하지 않습니다).
- `normalize: crypto_address`, `hex`, `url`은 `case_insensitive: true`와 함께 사용할 수 없습니다.
- 레지스트리 CI 검증과 런타임 노드 데이터 검사는 [배포 — CI 검증 항목](../develop/publishing.md#what-ci-enforces) 및 [Type Pack — 앱의 노드 데이터 검사](../develop/typepacks.md#what-the-app-checks-on-node-data)를 참고하세요.

## 참고 {#next-see-also}

- [Type Pack 개발](../develop/typepacks.md) — 작성 가이드와 예제
- [플러그인 매니페스트 스키마](plugin-schema.md) · [레지스트리 엔트리 스키마](registry-schema.md)
