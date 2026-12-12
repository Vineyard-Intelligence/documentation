# 퀵스타트: 첫 플러그인

VINEYARD 플러그인을 작성하고, 유닛 테스트를 돌리고, 앱에서 실행하는 전체 과정을 다룹니다. 완료하면 `definePlugin({ manifest, run })`을 내보내는 단일 `dist/main.js` ESM 번들, Vitest 테스트, 그리고 개발자 로더 실행까지 마치게 됩니다.

## 1. 프로젝트 설정 {#1-set-up-a-repo-and-bundler}

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm i -D esbuild typescript vitest
```

[`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" }(현재 앱 사본)를 `src/sdk.ts`로 내려받고 `package.json`에 빌드 스크립트를 추가합니다.

```json
{
  "scripts": {
    "build": "esbuild src/main.ts --bundle --format=esm --outfile=dist/main.js"
  }
}
```

**단일 자체 완결 ESM 파일**을 출력하는 번들러(esbuild, Vite 라이브러리 모드, Rollup 등)라면 무엇이든 사용할 수 있습니다.

## 2. `definePlugin({ manifest, run })` 작성 {#2-write-defineplugin-manifest-run}

전체 그래프(`consumes: []`)를 대상으로 무작위 노드 1개만 남기고 나머지를 삭제 스테이징하는 예제(단순화한 **Korean Roulette**)입니다.

```ts
// src/main.ts
import { definePlugin } from "./sdk";

export default definePlugin({
  manifest: {
    identifier: "com.example.plugins.korean_roulette",
    content_type: "vineyard:plugin",
    name: "Korean Roulette",
    version: "1.0.0",
    description: "Keep one random node; delete everything else.",
    platforms: {
      primary: "web",
      web: { runtime: "sandbox-js", entry: "dist/main.js" },
    },
    io: { consumes: [], produces: [] },
    scopes: { graph: ["node:read", "node:delete", "edge:delete"] },
    lifecycle: {},
  },
  async run(ctx) {
    const { nodes } = await ctx.graph!.list!();
    if (nodes.length === 0) return { summary: "empty graph" };

    const survivor = nodes[Math.floor(Math.random() * nodes.length)];
    const doomed = nodes.filter((n) => n.id !== survivor.id).map((n) => n.id);

    await ctx.graph!.deleteNodes!(doomed);
    return { summary: `survivor: ${survivor.id}`, counts: { deleted: doomed.length } };
  },
});
```

- `ctx.graph`와 각 메서드는 해당 [스코프](../reference/scopes.md)가 승인되지 않으면 `undefined`이므로 TypeScript 타입상 선택적입니다.
- 모든 그래프 변경은 `ctx`를 통해 스테이징되며, 반환값 `RunResult`(`{ summary?, counts? }`)는 Tasks 패널 표시용입니다.
- 매니페스트 상세는 [플러그인 매니페스트 및 팩](plugin-manifest.md), 샌드박스 제약은 [샌드박스 및 보안](security.md)을 참고하세요.

## 3. `createMockContext`로 유닛 테스트 {#4-unit-test-with-createmockcontext}

앱이나 네트워크 없이 `run(ctx)`를 로컬에서 테스트합니다.

```ts
// test/korean_roulette.test.ts
import { describe, it, expect } from "vitest";
import { createMockContext } from "../src/sdk";
import plugin from "../src/main";

describe("Korean Roulette", () => {
  it("keeps exactly one node", async () => {
    const nodes = [
      { id: "a", type: "infrastructure.ip_address", data: {} },
      { id: "b", type: "infrastructure.ip_address", data: {} },
      { id: "c", type: "infrastructure.ip_address", data: {} },
    ];

    const ctx = createMockContext({
      nodes,
      grantedScopes: { graph: ["node:read", "node:delete", "edge:delete"] },
    });

    const result = await plugin.run(ctx);
    expect(ctx.mock.deletedNodeIds).toHaveLength(2);
    expect(result?.counts?.deleted).toBe(2);
  });
});
```

`ctx.mock`(`createdNodes`, `updatedNodes`, `deletedNodeIds`, `createdEdges`, `deletedEdgeIds`, `progress`, `retained`)로 결과를 검증할 수 있습니다. 목과 실제 앱의 차이는 [`createMockContext`로 테스트하기](sdk.md#testing-with-createmockcontext)를 참고하세요.

## 4. 앱에서 테스트 (개발자 로더) {#5-load-it-in-the-app-dev-loader}

1. `npm run build`로 `dist/main.js`를 생성합니다.
2. 2단계의 `manifest` 객체를 저장소 루트에 `plugin.manifest.json`으로 저장합니다(`identifier`는 `definePlugin`과 일치해야 하며, `platforms.web.entry`는 매니페스트 폴더 기준 상대 경로입니다).
3. `plugin.manifest.json`과 `dist/main.js`를 GitHub 저장소에 푸시합니다.
4. VINEYARD에서 **Settings → Plugins → Development → Load a pack from a URL**을 열고 **Plugin Pack**을 선택한 뒤 아래 URL을 입력합니다.
   ```text
   https://cdn.jsdelivr.net/gh/<you>/<repo>@<commit>/plugin.manifest.json
   ```
5. 테스트용 프로젝트를 다시 열어 플러그인을 실행하고 스테이징된 변경 세트를 검토합니다.

!!! note "`localhost`가 아니라 jsDelivr를 쓰는 이유"
    `app.vineyard.run`과 배포된 데스크탑 앱은 `https://cdn.jsdelivr.net/gh/`에서만 플러그인 코드를 로드합니다(`localhost` URL은 코드 로드 단계에서 거부됩니다). `ctx.progress.log`는 무시되고 배포된 데스크탑 앱에는 DevTools가 없으므로 실행 상태는 `ctx.progress.set({ message })`로 출력하세요.

!!! warning "개발자 로더 주의사항"
    개발자 로더는 레지스트리 다이제스트 검증을 건너뛰고 스코프를 자동 승인할 수 있으며, 기기·계정별로 저장됩니다. 신뢰하는 코드에만 사용하고, 배포 후에는 일반 설치 경로로 다시 검증하세요.

## 5. 배포하기 {#7-going-live}

한 번들에 여러 플러그인을 담으려면 `definePluginPack`을 사용하세요([플러그인 매니페스트 및 팩](plugin-manifest.md#plugin-packs)). 준비가 되면 `Vineyard-Intelligence/registry`에 단일 파일 PR을 올립니다([배포, 게시 및 업데이트](publishing.md)).
