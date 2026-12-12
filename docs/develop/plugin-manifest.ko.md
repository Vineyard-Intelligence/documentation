# 플러그인 매니페스트 및 팩

플러그인 매니페스트(`vineyard:plugin`)는 단일 플러그인의 식별자, 런타임 진입점, 그래프 타입, 실행 전 폼, 권한을 정의합니다. **Plugin Pack**(`vineyard:pluginpack`)은 여러 플러그인을 하나의 번들과 하나의 레지스트리 엔트리로 묶습니다. 전체 필드 제약은 [플러그인 매니페스트 스키마](../reference/plugin-schema.md)를 참고하세요.

## 식별자 및 AI 검색성 {#identity}

필수 키: `identifier`(`<ns>.plugins.<name>`), `content_type`(`"vineyard:plugin"`), `name`, `version`(SemVer), `description`, `platforms`, `io`, `scopes`, `lifecycle`. 선택 메타데이터: `author`, `license`, `icon`(kebab-case [lucide](https://lucide.dev/icons/) 이름), `thumbnail_url`(저장소 상대 경로).

!!! tip "AI 에이전트도 `description`을 읽습니다"
    AI 에이전트는 `description`으로 플러그인을 고르고 각 파라미터의 `description`(또는 `title`)을 읽습니다. 300자를 넘는 파라미터 설명은 에이전트가 해당 플러그인을 자세히 조회하기 전까지 첫 문장만 표시되므로, 핵심 규칙을 첫 문장에 적으세요.

## 플랫폼 {#platforms}

```json
"platforms": {
  "primary": "web",
  "web": { "runtime": "sandbox-js", "entry": "dist/pack.mjs" }
}
```

브라우저와 데스크탑 모두 `platforms.web`(`runtime: "sandbox-js"`)을 실행합니다(자체 `platforms.web`이 없는 팩 멤버는 팩의 설정을 상속). `web_probe`처럼 데스크탑 전용 기능이 필요하면 `primary: "desktop"`을 설정하세요. 웹 앱에서는 숨기지 않고 **Desktop only**로 비활성 표시합니다. `platforms.desktop`, `web-proxy`, `fallback`은 스키마에 예약된 보류 필드로 호스트가 읽지 않습니다.

## `io` — 소비 및 생성 타입 {#io}

```json
"io": {
  "consumes": [
    { "typepack": "run.vineyard.typepacks.infrastructure", "category": "infrastructure", "name": "ip_address" }
  ],
  "produces": [
    { "typepack": "run.vineyard.typepacks.infrastructure", "category": "infrastructure", "name": "netblock" }
  ]
}
```

- **`consumes`**는 **Run plugins…** 패널의 노출 위치를 결정합니다. 일치하는 타입이 있으면 *Matches selection*에, 빈 배열(`[]`)이면 *Whole-graph / input via form*에 표시됩니다. `consumes`가 비어 있고 `params`가 하나 이상 있는 플러그인은 AI 에이전트의 쿼리 도구로도 제공됩니다.
- **`produces`**는 정보용(마켓플레이스 칩, 실행 패널 검색)이며 `createNode`가 생성할 수 있는 타입을 제한하지 않습니다.

## `params` — 실행 전 폼 {#params}

`params`는 실행 전 폼을 렌더링하는 JSON Schema(draft 2020-12)이며 제출된 값이 `ctx.params`로 전달됩니다.

```json
"params": {
  "type": "object",
  "properties": {
    "from": { "type": "string", "description": "Earliest capture date, YYYYMMDD." },
    "limit": { "type": "integer", "description": "Max captures per node (1–500). Default 50." },
    "drop_duplicates": { "type": "boolean", "description": "Keep only the newest capture per digest." }
  }
}
```

폼은 `title`, `description`, `type`, `enum`, `required`(입력 전 Run 비활성화)를 읽습니다. `default`, `pattern`, `minimum`, `maximum`은 적용되지 않고 AI 에이전트 호출은 `required`도 건너뛰므로, 항상 `run(ctx)` 내부에서 검증하고 기본값을 채우세요.

### 파일 필드 {#file-fields}

`"format": "file"`을 선언하면 드래그 앤 드롭 파일 선택기가 렌더링됩니다(다중 선택은 `"type": "array"`, 드래그·선택 시 MIME 필터는 `"accept"`). `ctx.params.<key>`에는 브라우저 `File` 객체(또는 `File[]`)가 전달되며 `await file.arrayBuffer()`로 읽습니다.

- 제한: **파일당 25 MB**, **실행당 250 MB**, **최대 50개 파일**.
- 다중 파일은 **한 번의 실행**으로 전달됩니다. 메모리 급증을 피하려면 `Promise.all` 대신 하나씩 순회하며 `ctx.signal.aborted`를 확인하고 `ctx.progress.set`으로 진행률을 보고하세요.

!!! danger "`params`에 비밀값 금지"
    `params` 값은 실행 기록에 남습니다. API 키나 토큰은 [`scopes.config`](../reference/scopes.md#config)에 `"secret": true`로 선언하세요.

## `scopes` 및 `lifecycle` {#scopes}

```json
"scopes": {
  "graph": ["node:read", "node:create", "node:update", "edge:create"],
  "network": [{ "endpoint": "https://rdap.org/", "methods": ["GET"], "purpose": "Look up IP netblock in RDAP." }]
},
"lifecycle": { "timeout_ms": 60000 }
```

`scopes`에 선언하지 않은 `ctx` 기능은 제공되지 않습니다([스코프 레퍼런스](../reference/scopes.md)). `lifecycle`에서는 `timeout_ms`만 적용됩니다(기본 10분, 최대 60분 — [SDK 및 생명주기](sdk.md#lifecycle)).

## 여러 플러그인 묶기 (Plugin Pack) {#plugin-packs}

단일 ESM 번들은 플러그인 1개, 배열, 또는 `definePluginPack` 객체를 기본 내보내기로 제공할 수 있으며, 호스트가 `flattenPlugins`로 정규화합니다.

```ts
import { definePlugin, definePluginPack } from "./sdk";

export default definePluginPack({
  identifier: "com.example.pluginpacks.recon",
  content_type: "vineyard:pluginpack",
  name: "Recon Pack",
  version: "1.0.0",
  plugins: [definePlugin({ manifest: m1, run: r1 }), definePlugin({ manifest: m2, run: r2 })],
});
```

- **멤버별 격리:** 펼쳐진 각 플러그인은 본인 스코프만 가진 별도 Web Worker에서 실행됩니다.
- **팩 매니페스트 JSON (`vineyard:pluginpack`):** 팩 수준 `identifier`(`<ns>.pluginpacks.<name>`), `name`, `version`, `summary`(≤250자), `description`(≤16,000자 Markdown), `author`, `thumbnail_url`, `platforms.web.entry`, 그리고 멤버 매니페스트 배열 `plugins`(각 `identifier`는 번들의 `definePlugin`과 일치)를 담습니다. 팩 공통 필드(`author`, `thumbnail_url`, `marketing_url`, `latest_url`)는 멤버에서 생략합니다.
- **레지스트리 투영:** 팩 하나가 레지스트리 행 하나를 차지하며 CI가 `plugin_count`와 통합 `scopes_summary`를 계산합니다. 게시 시에는 반드시 `vineyard:pluginpack`을 사용해야 합니다(단독 `vineyard:plugin`은 `summary`와 Markdown `description` 페이지를 동시에 담을 수 없으므로 플러그인 1개라도 1멤버 팩으로 게시).
- **식별자 규칙:** 팩은 `<ns>.pluginpacks.<name>`, 멤버는 `<ns>.plugins.<name>` 형식이어야 하며 앱 내부 writer ID(`run.vineyard.agent`, `.merge`, `.retest`, `.value`)는 금지됩니다. 위반 시 앱이 팩 전체를 거부합니다.

## 참고 {#next-see-also}

- [플러그인 매니페스트 스키마](../reference/plugin-schema.md) · [스코프 레퍼런스](../reference/scopes.md)
- [SDK, `ctx` 및 생명주기](sdk.md) · [배포, 게시 및 업데이트](publishing.md)
