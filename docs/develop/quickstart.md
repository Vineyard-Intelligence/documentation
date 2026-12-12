# Quickstart — your first plugin

Build, unit-test, and run a Vineyard plugin end to end. You will end up with a single `dist/main.js` ESM bundle exporting `definePlugin({ manifest, run })`, a Vitest unit test, and the plugin running in Vineyard via the dev loader.

## 1. Set up the project

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm i -D esbuild typescript vitest
```

Download [`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" } (the current app copy) into `src/sdk.ts` and add a build script to `package.json`:

```json
{
  "scripts": {
    "build": "esbuild src/main.ts --bundle --format=esm --outfile=dist/main.js"
  }
}
```

Any bundler that outputs **one self-contained ESM file** (esbuild, Vite library mode, Rollup) works.

## 2. Write `definePlugin({ manifest, run })`

This example (a simplified **Korean Roulette**) operates on the whole graph (`consumes: []`), keeps one random node, and stages deletion of the rest.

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

- `ctx.graph` and its methods are optional in TypeScript because they are `undefined` unless the matching [scope](../reference/scopes.md) is granted.
- All graph effects go through `ctx` and are staged for review; the returned `RunResult` (`{ summary?, counts? }`) is display-only in the Tasks panel.
- See [Plugin manifests & packs](plugin-manifest.md) for manifest fields and [Sandbox & security](security.md) for sandbox limits.

## 3. Unit-test with `createMockContext`

Test `run(ctx)` locally with no app or network:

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

Assert against `ctx.mock` (`createdNodes`, `updatedNodes`, `deletedNodeIds`, `createdEdges`, `deletedEdgeIds`, `progress`, `retained`). See [Testing with `createMockContext`](sdk.md#testing-with-createmockcontext) for mock-vs-app differences.

## 4. Test in Vineyard (dev loader)

1. Run `npm run build` to emit `dist/main.js`.
2. Save the `manifest` object from step 2 as `plugin.manifest.json` at the repo root (its `identifier` must match `definePlugin`, and `platforms.web.entry` resolves relative to the manifest's folder).
3. Push both `plugin.manifest.json` and `dist/main.js` to a GitHub repository.
4. In Vineyard, open **Settings → Plugins → Development → Load a pack from a URL**, choose **Plugin Pack**, and enter:
   ```text
   https://cdn.jsdelivr.net/gh/<you>/<repo>@<commit>/plugin.manifest.json
   ```
5. Reopen a throwaway project, run the plugin, and inspect its staged change set.

!!! note "Why jsDelivr, not `localhost`?"
    `app.vineyard.run` and the packaged desktop app load plugin code **only** from `https://cdn.jsdelivr.net/gh/` (a `localhost` URL fails before code loads). Report runtime status via `ctx.progress.set({ message })`, since `ctx.progress.log` is discarded and the packaged desktop app has no DevTools.

!!! warning "Dev loader scope & integrity"
    The dev loader skips registry digest checks and may auto-approve scopes, kept on this device per account. Use it only for code you trust, and re-test through a normal install once published.

## 5. Publish

To ship multiple plugins in one bundle, wrap them with `definePluginPack` ([Plugin manifests & packs](plugin-manifest.md#plugin-packs)). When ready, submit a one-file PR to `Vineyard-Intelligence/registry` — see [Distribution, publishing & updates](publishing.md).
