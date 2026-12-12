# Type Pack 개발

Type Pack(`vineyard:typepack`)은 그래프와 플러그인이 사용하는 **노드 엔티티 타입**을 정의합니다. 엣지에는 타입이 없으며 관계는 자유 텍스트 라벨로 표현합니다. 전체 스키마 필드와 정규화 규칙은 [Type Pack 스키마](../reference/typepack-schema.md)를 참고하세요.

## 문서 및 엔티티 구조 {#top-level-fields}

```jsonc
{
  "identifier": "com.example.typepacks.infrastructure",
  "content_type": "vineyard:typepack",
  "version": "1.0.0",
  "name": "Infrastructure",
  "summary": "Network infrastructure entities.",
  "description": "## What it models\n\n…",
  "license": "Apache-2.0",
  "types": [
    {
      "category": "infrastructure",      // snake_case, <=31자
      "name": "ip_address",              // 정규화 타입: infrastructure.ip_address
      "display_name": "IP Address",
      "icon": "network",                 // URI -> lucide kebab-case -> 글리프/이모지
      "color": "#60a5fa",                // 생략 시 category.name에서 색상 도출
      "label_property": "ip_address",    // properties에 존재하고 optional: false 필수
      "properties": {
        "ip_address":   { "type": "ip", "optional": false, "normalize": "ip", "case_insensitive": true },
        "country_code": { "type": "string", "validator": { "regex": "^[A-Z]{2}$" }, "optional": true },
        "asn":          { "type": "integer", "validator": { "min": 1, "max": 4294967295 }, "optional": true }
      }
    }
  ]
}
```

- **`label_property`:** 기본 표시 라벨 키(반드시 non-optional).
- **`identity_properties`**(선택): 중복 판별 시 하나의 엔티티를 식별하는 키 목록(기본 `[label_property]`, 예: `identity.account`는 `["username", "platform"]`).
- **`label_template`**(선택): 여러 속성으로 표시 라벨을 구성(예: `"{username} · {platform}"`). 참조 필드가 비어 있으면 `label_property`로 폴백. 표시 전용.

## 속성 타입 및 검증기 {#property-types}

모든 속성에 `type`과 `optional`을 명시하세요(생성 시 누락을 거부하려면 `"optional": false`를 명시해야 하며, 생략하면 UI에 `*`만 표시되고 생성은 허용됩니다). `default`는 문서화 용도로만 허용됩니다. 비밀값·자격 증명은 노드 속성으로 모델링할 수 없습니다.

=== "enum"

    ```json
    "malware_type": { "type": "enum", "enum": ["trojan", "ransomware", "worm"], "optional": false }
    ```

=== "reference"

    ```json
    "observed_on": { "type": "reference", "reference": { "target": "infrastructure.ip_address" }, "optional": true }
    ```

=== "validator"

    ```json
    "cve_id": { "type": "string", "validator": { "regex": "^CVE-\\d{4}-\\d{4,}$" }, "optional": false }
    ```

### 앱이 노드 데이터에서 검사하는 항목 {#what-the-app-checks-on-node-data}

플러그인, AI 에이전트, Properties 패널이 노드를 쓸 때 기록된 필드(생성 시 필수 키 포함, 에이전트 `updateNode`는 변경된 필드만)를 검증합니다.

- **`type`:** 런타임 타입 일치(`string`/`text`/`hash`/`url`/`email`/`ip`/`date`/`datetime` → 문자열, `integer` → 정수, `number` → 유한 숫자, `boolean`/`array`/비배열 `object`; `reference`는 미검사).
- **`enum`:** 목록에 포함된 값인지 확인.
- **`validator.regex`:** 암묵적 앵커 없는 ECMAScript 정규식(전체 일치는 `^…$`), 선형 시간 실행. 4,096자 초과 값이나 미지원/복잡 패턴(전후방 탐색, 역참조, 2,000자 초과, 32중첩 그룹 초과, 2,000상태 초과)은 **검사 없이 통과**합니다. 거부 메시지는 정규식 대신 속성의 `description`(최대 280자)을 인용하므로 입력 형식을 명확히 적으세요.
- **`validator.min` / `max`:** 숫자 범위.
- **`"optional": false`:** 생성 시 비어 있지 않아야 함.

`min_length`, `max_length`, `format`, 미선언 키, 빈 값(`null`/`""`)은 강제되지 않습니다.

## 식별, 정규화 및 중복 제거 {#type-identity-storage}

- **정확한 정규화 타입:** `Node.type`과 플러그인 `io.consumes`/`io.produces`는 `"<category>.<name>"`을 사용합니다. 설치된 팩에 정의되지 않은 타입으로 노드를 생성하면 거부됩니다.
- **`case_insensitive` vs `normalize`:** 대소문자가 개체를 구분하지 않을 때(핸들, 도메인, 이메일, 해시)는 `case_insensitive: true`를 쓰고, Base58 암호화폐 주소나 URL 경로에는 절대 쓰지 마세요. 혼합/구조화된 형식은 `normalize`(`hostname`, `ip`, `cidr`, `url`, `crypto_address`, `hex`)를 사용하며, `hostname`/`ip`/`cidr`에는 폴백용 `case_insensitive: true`를 함께 지정하고 나머지 셋에는 지정하지 마세요. 정확한 규칙은 [Type Pack 스키마 — `normalize` 규칙](../reference/typepack-schema.md#normalize-rules)을 참고하세요.
- **`duplicate_key: true`:** 생성 이후 채워지는 정규화 필드(예: 전화번호 `e164`)를 지정해, 자동 병합 없이 중복 후보로 보고합니다.

## 버저닝 {#versioning}

`version`은 콘텐츠 SemVer입니다. **MINOR/PATCH**는 추가·수정, **MAJOR**는 타입 이름 변경·제거입니다. 기존 노드는 저장된 `type` 문자열을 유지합니다(`Node.type_pack`에 `"<identifier>@<version>"` 기록). 플러그인 `typeRef`가 아직 Type Pack 버전을 고정하지 않으므로 MAJOR 업그레이드는 신중히 다루세요.

## 작성 체크리스트 {#validation-checklist}

저장소 CI에서 [`typepack.schema.json`](https://registry.vineyard.run/schemas/typepack.schema.json)으로 검증하세요(레지스트리 CI 검증 범위는 [배포 — CI 검증 항목](publishing.md#what-ci-enforces) 참고).

- [ ] 모든 속성에 `type`과 `optional` 명시(`label_property` 포함 필수 필드는 `"optional": false`).
- [ ] `validator`는 구조화 객체이며 전체 일치 `regex`는 `^…$`로 앵커링하고 전후방 탐색·역참조 미사용.
- [ ] `enum`/`reference` 속성에 필수 보조 키 포함.
- [ ] `normalize: crypto_address | hex | url`에 `case_insensitive: true` 미사용; `hostname | ip | cidr`에는 함께 사용.
- [ ] `duplicate_key`는 `identity_properties` 밖의 스칼라 속성.
- [ ] 다른 게시된 Type Pack과 `category.name` 충돌 없음.

## 참고 {#next-see-also}

- [Type Pack 스키마](../reference/typepack-schema.md) · [배포, 게시 및 업데이트](publishing.md)
- [기본 Type Pack(사용자 가이드)](../guide/typepacks.md)
