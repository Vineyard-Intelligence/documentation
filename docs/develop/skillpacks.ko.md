# Skill Pack 개발

Skill Pack(`vineyard:skillpack`)은 AI 에이전트가 `list_skills` / `load_skill`로 필요할 때 읽는 JSON **조사 플레이북**입니다. 코드를 실행하지 않으며 권한도 요구하지 않고, `requires`에 선언한 Plugin Pack에만 의존합니다.

## 문서 구조 {#the-document}

```jsonc
{
  "content_type": "vineyard:skillpack",
  "identifier": "run.vineyard.skillpacks.account_identity_pivot",
  "name": "Account & identity pivoting",
  "summary": "Turn one account or handle into the person's other accounts, and know when a shared username is NOT the same person.",
  "description": "## What it is for\n\n…",
  "author": "VINEYARD",
  "version": "3.1.2",
  "applies_to": ["identity.handle", "identity.account", "identity.email_address", "identity.person"],
  "triggers": ["account", "username", "handle", "email", "same person", "계정", "핸들", "동일인"],
  "requires": ["run.vineyard.pluginpacks.whatsmyname"],
  "overview": "팩의 목적과 상황별로 로드할 섹션을 안내하는 라우터…",
  "sections": [
    { "id": "from-handle", "summary": "사용자명에서 출발해 플랫폼 전반으로 확장.", "body": "…" },
    { "id": "corroborate", "summary": "두 계정이 동일인인지 판별.", "body": "…" }
  ],
  "starters": [
    {
      "id": "deep-dive-handle",
      "label": "Deep-dive one handle",
      "category": "Find accounts",
      "summary": "Spread a username across platforms and corroborate hits.",
      "prompt": "Deep dive on handle \"{{handle}}\". Context: {{context}}",
      "variables": [
        { "key": "handle", "label": "Handle or username", "placeholder": "example", "required": true },
        { "key": "context", "label": "Context (optional)", "multiline": true }
      ]
    }
  ]
}
```

| 필드 | 역할 |
|---|---|
| `identifier` | reverse-DNS `<ns>.skillpacks.<name>`. |
| `applies_to` | 플레이북 대상 노드 타입(`category.name`). |
| `triggers` | `list_skills`에서 에이전트에 노출되는 키워드 힌트. |
| `requires` | 절차에서 호출하는 Plugin Pack 식별자. 모든 필수 팩이 설치되어 있고 **현재 플랫폼에서 실행 가능**해야 스킬이 활성화됩니다(예: 웹에서는 데스크탑 전용 팩이 필요한 스킬 숨김). |
| `overview` | 에이전트가 팩의 용도와 로드할 섹션을 고르는 짧은 라우터. |
| `sections` | 필요 시 로드(`load_skill(id, section)`)되는 독립 절차(`id`, `summary`, `body`). |
| `starters` | `{{key}}` 빈칸이 있는 프롬프트 템플릿(`prompt` + `variables[]`, `category`로 그룹화). |

### 좋은 섹션 작성 팁 {#writing-good-sections}

- `overview`는 짧은 라우터로 유지하고, 각 `section`은 다른 섹션을 읽지 않고도 단독 수행할 수 있게 작성하세요.
- 확증 근거와 우연의 일치를 명확히 구분하고, 엣지 라벨에 결론 대신 관측된 증거를 쓰도록 지시하세요.

## 안전 모델 및 로더 제한 {#loader-limits}

스킬 텍스트는 도구 결과로 온디맨드 로드되므로 미사용 시 토큰 비용이 없습니다. 앱의 안전 규칙이 항상 플레이북보다 우선하며, 검토 우회나 외부 데이터 명령 실행 지시는 거부됩니다. `description`은 마켓플레이스 분석가용이며 에이전트는 `summary`, `overview`, `sections`만 읽습니다. 턴당 로드 예산은 **(스킬, 섹션) 12개**, 총 **~40,000자**입니다.

로더는 제어 문자를 제거(`overview`, `body`, `prompt`의 줄바꿈·탭 제외)하고, 제한 초과 텍스트를 잘라내며, 필수 키(`id`, `label`, `prompt`) 누락 항목과 중복 ID를 조용히 건너뜁니다.

| 필드 | 제한 |
|---|---|
| `identifier` | 200자 |
| `name`, 섹션 `summary`, 목록 항목(`applies_to`, `triggers`, `requires`) | 240자 (목록당 최대 32개) |
| `summary` / `description` | 250 / 16,000자 |
| `overview`, 각 섹션 `body` | 8,000자 |
| `sections` | 64개 (`id` ≤120자) |
| `starters` | 48개 (`id` ≤120, `label` ≤80, `summary` ≤200, `category` ≤40, `prompt` ≤1,200자) |
| 스타터당 `variables` | 8개 (`key` ≤40, `label` ≤80, `placeholder` ≤120자; 키는 `[A-Za-z0-9_.-]`) |

게시 전에 스타터 변수를 검증하세요(미선언·미사용 `{{key}}`나 중복 ID는 레지스트리가 검사하지 않으므로 [`validate.yml`](https://github.com/Vineyard-Intelligence/skillpack-account-identity-pivoting/blob/main/.github/workflows/validate.yml)을 저장소에 복사해 사용하세요). 앱의 **Run ▸ Skill packs ▸ New skill pack**에서 초안을 작성·검증하고 **Export JSON**으로 내보낼 수도 있습니다(게시 전 `local.project.skillpacks.*` 식별자를 본인 네임스페이스로 변경).

## 레지스트리에 게시하기 {#publishing-to-the-registry}

[배포, 게시 및 업데이트](publishing.md)의 PR 절차를 따릅니다. 샘플 `packs/<identifier>.json` 엔트리:

```json
{
  "identifier": "run.vineyard.skillpacks.account_identity_pivot",
  "content_type": "vineyard:skillpack",
  "name": "Account & identity pivoting",
  "author": "VINEYARD",
  "summary": "Turn one account or handle into the person's other accounts, and know when a shared username is NOT the same person.",
  "repo": "Vineyard-Intelligence/skillpack-account-identity-pivoting",
  "ref": "77e1444b3422cb41c2a1d382730489b745ade5a6",
  "path": "skillpacks/account-pivot.skill.json",
  "version": "3.1.2",
  "applies_to": ["identity.handle", "identity.account", "identity.email_address", "identity.person"],
  "section_count": 5,
  "requires": ["run.vineyard.pluginpacks.whatsmyname"]
}
```

## 참고 {#next-see-also}

- [배포, 게시 및 업데이트](publishing.md) · [레지스트리 엔트리 스키마](../reference/registry-schema.md#skill-pack-entry)
- [Skill Pack 사용하기(사용자 가이드)](../guide/skillpacks.md)
