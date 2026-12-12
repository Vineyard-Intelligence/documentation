# 레퍼런스

VINEYARD 팩 매니페스트, 레지스트리 엔트리, 권한 스코프의 필드별 규격입니다. 개념 설명과 작성 가이드는 [개발자 가이드](../develop/index.md)를 참고하세요.

## 페이지 {#pages}

| 페이지 | 다루는 내용 |
|---|---|
| [플러그인 매니페스트 스키마](plugin-schema.md) | `vineyard:plugin` 매니페스트 필드(`identifier`, `platforms`, `io`, `params`, `scopes`, `lifecycle`). |
| [Type Pack 스키마](typepack-schema.md) | `vineyard:typepack` 엔티티 타입, 속성, 정규화 규칙, 검증기. |
| [레지스트리 엔트리 스키마](registry-schema.md) | `community-pluginpacks.json`, `community-typepacks.json`, `community-skillpacks.json` 카탈로그 행. |
| [스코프 레퍼런스](scopes.md) | `manifest.scopes` 키, `graph` 동사, 각 스코프가 여는 `ctx` 멤버. |

## 정식 JSON-Schema {#where-the-canonical-artifacts-live}

권위 있는 스키마는 `Vineyard-Intelligence/registry`의 `schemas/`에 있습니다. 문서와 스키마가 어긋나면 스키마가 우선합니다. 레지스트리 CI는 레지스트리 엔트리만 스키마로 검증하며, 팩 문서는 CI나 앱에서 스키마 검증하지 않습니다(팩 저장소 CI에서 직접 검증하세요).

| 파일 | 대상 |
|---|---|
| [`schemas/plugin.schema.json`](https://registry.vineyard.run/schemas/plugin.schema.json) | `vineyard:plugin` 매니페스트 |
| [`schemas/pluginpack.schema.json`](https://registry.vineyard.run/schemas/pluginpack.schema.json) | `vineyard:pluginpack` 매니페스트(스키마 자체가 레퍼런스) |
| [`schemas/typepack.schema.json`](https://registry.vineyard.run/schemas/typepack.schema.json) | `vineyard:typepack` 문서 |
| [`schemas/registry-plugin-entry.schema.json`](https://registry.vineyard.run/schemas/registry-plugin-entry.schema.json) | `community-pluginpacks.json` 행 |
| [`schemas/registry-typepack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-typepack-entry.schema.json) | `community-typepacks.json` 행 |
| [`schemas/registry-skillpack-entry.schema.json`](https://registry.vineyard.run/schemas/registry-skillpack-entry.schema.json) | `community-skillpacks.json` 행 |

Skill Pack 문서는 JSON Schema가 없으며, 형식은 [Skill Pack](../develop/skillpacks.md#the-document)에서 정의합니다.

## 네이밍 규칙 {#naming-at-a-glance}

- **식별자(Identifier):** 본인 네임스페이스 아래 reverse-DNS — `<ns>.(plugins|pluginpacks|typepacks|skillpacks).<name>` (`run.vineyard`는 퍼스트파티 전용).
- **판별자(`content_type`):** `vineyard:plugin`, `vineyard:pluginpack`, `vineyard:typepack`, `vineyard:skillpack`.
- **버전:** 모든 문서에서 SemVer 문자열 사용.
- **엔티티 타입:** `category.name` 정규화 형식(예: `infrastructure.ip_address`).
