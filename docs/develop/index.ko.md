# 개발자 가이드

본인의 GitHub 저장소에서 **Plugin Pack**, **Type Pack**, **Skill Pack**을 작성하고 `Vineyard-Intelligence/registry`에 메타데이터 포인터 파일 하나를 추가해 VINEYARD를 확장할 수 있습니다.

## 아키텍처 및 원칙 {#architecture}

VINEYARD는 플러그인과 Type Pack을 서버가 아니라 **사용자의 앱**(브라우저 또는 데스크탑)에서 실행합니다.

```mermaid
flowchart LR
    A["작성자 저장소<br/>GitHub @ 커밋 SHA"] -- "PR: 메타데이터 1파일" --> R["레지스트리<br/>메타데이터 + 다이제스트"]
    R -- "포인터 해석" --> H["앱 / 호스트 브리지"]
    A -. "jsDelivr 로드<br/>+ SHA-256 검증" .-> H
    H -- "Comlink 프록시<br/>(승인된 스코프만)" --> W["Web Worker 샌드박스<br/>DOM·직접 네트워크 없음"]
    W -- "ctx.graph 쓰기" --> S["스테이징 저장소"]
    S -- "분석가 승인" --> G["프로젝트 그래프"]
    style R fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style H fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

- **클라이언트 실행:** 서버는 팩 포인터와 그래프 API만 담당하며 플러그인 코드를 실행하거나 호스팅하지 않습니다.
- **메타데이터 전용 레지스트리:** 엔트리는 `repo@<커밋-SHA>/path`만 가리킵니다. 클라이언트가 jsDelivr로 팩을 내려받고 `registry/approved-*.json`의 SHA-256 다이제스트를 검증합니다.
- **최소 권한:** 플러그인 JS는 DOM·사이트 스토리지·직접 네트워크가 차단된 전용 Web Worker에서 실행됩니다. `ctx`는 승인된 [스코프](../reference/scopes.md)만 노출하며, 그래프 쓰기는 분석가 검토 전까지 스테이징됩니다.
- **일시적 실행:** 실행 기록은 클라이언트에만 남으며(검토 대기 변경 세트는 기기에 7일간 보관), 승인된 그래프 변경만 서버에 저장됩니다.

### 실행 흐름 {#end-to-end-flow}

1. **게시:** 팩을 GitHub에 푸시하고 불변 커밋 SHA로 고정한 `packs/<identifier>.json` PR을 엽니다.
2. **설치 및 로드:** 설치 시 프로젝트에 `{ identifier, url, version }` 포인터가 저장됩니다. 프로젝트를 열 때 레지스트리 대조를 거치며, 플러그인 실행 시 번들을 내려받아 해시를 검증합니다.
3. **샌드박스:** 호스트가 모듈을 전용 Web Worker에 로드하고 선언된 스코프만 열린 [Comlink](https://github.com/GoogleChromeLabs/comlink) `ctx` 프록시를 전달합니다.
4. **스테이징 및 적용:** 그래프 읽기는 라이브 그래프에서 수행되고, 쓰기는 변경 세트에 쌓였다가 분석가가 **Apply**를 누를 때 반영됩니다(AI 에이전트의 **Apply automatically** 예외는 [샌드박스 및 보안](security.md#graph-writes-are-staged-not-applied) 참고).

## 세 가지 팩 종류 {#the-three-content-types}

| 종류 | `content_type` | 식별자 | 설명 |
|---|---|---|---|
| **Plugin Pack** | `vineyard:pluginpack` | `<ns>.pluginpacks.<name>` | 하나 이상의 `definePlugin({ manifest, run })`을 내보내는 단일 ESM 번들. |
| **Type Pack** | `vineyard:typepack` | `<ns>.typepacks.<name>` | 노드 엔티티 타입(속성, 검증기, 아이콘, 정규화)을 정의하는 JSON. |
| **Skill Pack** | `vineyard:skillpack` | `<ns>.skillpacks.<name>` | AI 에이전트가 참조하는 JSON 조사 플레이북. 코드·권한 없음. |

`<ns>`에는 본인 소유의 reverse-DNS 접두사(2단계 이상, 예: `com.acme`, `io.github.yourname`)를 사용하세요. `run.vineyard.*`는 퍼스트파티 전용입니다.

## 사전 준비 및 지원 런타임 {#prerequisites}

- **Plugin Pack:** JS/TS, 단일 파일 SDK([`sdk.ts`](../assets/sdk/sdk.ts){ download="sdk.ts" }), 단일 ESM 출력 번들러(esbuild, Vite 등).
- **Type Pack · Skill Pack:** 일반 JSON — 빌드 도구 불필요.
- **현재 지원 런타임:** 브라우저와 데스크탑 모두 `platforms.web`(`runtime: "sandbox-js"`)을 실행합니다(데스크탑은 `web_probe`와 CORS 완화를 추가하며, 데스크탑 전용은 `platforms.primary: "desktop"`으로 표시). `platforms.desktop`, `web-proxy`, `native`/`subprocess`는 스키마상 보류된 설계로 호스트가 읽지 않습니다.
