# KagentiStatus

## Purpose

Use **Kagenti Status** (`kagenti_status`) for an at-a-glance overview of the Kagenti agent platform across clusters — total and ready agents, registered MCP tools, active/total builds, top frameworks, per-cluster agent and tool counts, and recent builds. It is **card 1 (the suite lead)** of the `kagenti` card suite (v0.4 core scope per [ROADMAP.md](../ROADMAP.md) line 62: `"kagent/kagenti integration - Full agent lifecycle management through MCP-compatible interfaces"`).

It is also the console's cleanest specimen of the **demo-until-installed pattern**: a bespoke card with **no declarative config at all** that renders optimistic demo data immediately, swaps to live data only when the fetch returns non-empty results, and is cited by name in the shared cache layer ([cacheFallback.ts](../../web/src/lib/cache/cacheFallback.ts) lines 68–90).

### Placement & Render Path

| Dashboard | Card ID | Width × height |
| :--- | :--- | :--- |
| [AI Agents](../../web/src/config/dashboards/ai-agents.ts) (Kagenti tab, first card, line 27) | `kagenti-status-1` | 4 × 5 |

The AI Agents dashboard is a `UnifiedDashboardConfig` with tabs (`kagenti` first, `kagent` second, lines 22–45), rendered by [AIAgents.tsx](../../web/src/components/aiagents/AIAgents.tsx) through [DashboardPage](../../web/src/lib/dashboards/DashboardPage.tsx) → [DashboardComponents.tsx](../../web/src/lib/dashboards/DashboardComponents.tsx) line 92 (`CARD_COMPONENTS[card.card_type]`) → `CardWrapper` with `isDemoData={DEMO_DATA_CARDS.has(card.card_type)}` (line 119). This is a **third render path**, distinct from both the classic dashboard grid ([SharedSortableCard.tsx](../../web/src/components/dashboard/SharedSortableCard.tsx)) and the config-preferring unified grid ([lib/unified/dashboard/DashboardGrid.tsx](../../web/src/lib/unified/dashboard/DashboardGrid.tsx)).

### Identity Anchors

- **Manifest:** zero-based `cardTypes` index **161 of 361** in [card-registry-manifest.json](../../web/src/components/cards/card-registry-manifest.json) (between `kagenti_security_posture` at 160 and `kagenti_tool_registry` at 162).
- **Registry:** [cardRegistry.aiml.ts](../../web/src/components/cards/cardRegistry.aiml.ts) line 34 (`safeLazy` import), line 113 (`CARD_COMPONENTS`), line 219 (chunk preloader), and line 269 (`defaultWidths: 4`). Not registered in `cardRegistry.core.ts`.
- **No declarative config (inverse specimen):** `web/src/config/cards/` has no kagenti files, `kagenti_status` is absent from [cardTypeKeys.ts](../../web/src/config/cards/cardTypeKeys.ts), and there is no `UNIFIED_ENTRY_CONFIGS` entry. Because `hasUnifiedConfig('kagenti_status')` is `false`, the config-preferring unified grid takes its component-only fallback path.
- **Catalog & metadata:** [cardCatalog.ts](../../web/src/components/dashboard/shared/cardCatalog.ts) line 236 (AI Agents category, `"Kagenti Overview"`, `"Agent platform status - agents, tools, builds, and security posture across clusters"`, visualization `status`); [cardTitles.ts](../../web/src/components/cards/cardTitles.ts) line 170 (`'Kagenti Status'` — note the dashboard placement overrides this with `'Kagenti Overview'`, a title divergence); [cardDescriptions.ts](../../web/src/components/cards/cardDescriptions.ts) line 139; [cardIcons.ts](../../web/src/components/cards/cardIcons.ts) line 222 (`Activity`, purple); [cardInstallMap.ts](../../web/src/lib/cards/cardInstallMap.ts) line 92 (`project: 'Kagenti'`, `missionKey: 'install-kagenti'`).
- **Width divergence:** `defaultWidths` in `cardRegistry.aiml.ts` (line 269) specifies `4` and the AI Agents dashboard placement pins `4 × 5`, whereas [dashboardUtils.ts](../../web/src/components/dashboard/dashboardUtils.ts)'s `getDefaultCardSize` table has no `kagenti_status` entry, so the generic add-a-card path falls back to `{ w: 4, h: 3 }` (height `3` vs. `5`).

## Data Sources

- **Primary Hooks (tri-hook fan-out):** [KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx) lines 63–81 calls three hooks from [kagenti.ts](../../web/src/hooks/mcp/kagenti.ts) (340 lines; hooks at lines 221, 238, 255, 272, 290):
  - `useKagentiAgents({ cluster: config?.cluster })` (lines 62–67)
  - `useKagentiBuilds({ cluster: config?.cluster })` (lines 69–74)
  - `useKagentiTools({ cluster: config?.cluster })` (lines 76–81)
  - Each hook wraps `useCache` with `demoData`, `demoWhenEmpty: true`, and `enabled: !isAgentUnavailable()`.
- **Page-stats vs. card-tiles split:** The card does **not** call `useKagentiSummary` (which feeds the page-level stats row in [AIAgents.tsx](../../web/src/components/aiagents/AIAgents.tsx) line 29); instead, the card re-derives its own tile counts and distributions from the three raw hooks ([KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx) lines 100–125) over the same underlying cache.
- **Support Hooks:** `useCardLoadingState` ([KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx) lines 91–97) and `useTranslation('cards')` (line 61).
- **Provider Priority (agent-only, no `/api/mcp/*`):**
  - Fetcher `agentFetchAllClusters` ([kagenti.ts](../../web/src/hooks/mcp/kagenti.ts) lines 175–218) deduplicates clusters by server, fans out with `mapSettledWithConcurrency`, stamps each item with its cluster name, and throws a deduplicated multi-cluster error only when all clusters fail (lines 201–206).
  - Endpoints `/kagenti/agents`, `/kagenti/builds`, `/kagenti/cards`, `/kagenti/tools`, and `/kagenti/summary` are served by the local agent's Go server at [server_routes.go](../../pkg/agent/server_routes.go) lines 221–225 (`handleKagentiAgents`, etc. in [kagent_compat.go](../../pkg/agent/kagent_compat.go)). Unlike storage cards, the `kagenti` suite does not go through `/api/mcp/*` and is agent-mode only (`enabled: !isAgentUnavailable()`).
- **Demo-Until-Installed Mechanism:**
  - [cacheFallback.ts](../../web/src/lib/cache/cacheFallback.ts) lines 68–90 explicitly cites Kagenti: *"This handles 'demo until X is installed' cards (e.g., Kagenti) that are in DEMO_DATA_CARDS but fetch live data that returns empty when the feature isn't installed."*
  - While the live fetch runs, `showOptimisticDemo` renders `demoData` immediately without skeleton flicker (guarded so a warm cache is never discarded, `#3397`), swaps to live data only if non-empty, and reports `isDemoFallback: shouldFallbackToDemo || !effectiveEnabled || showOptimisticDemo` (line 90).
  - Hand-written demo generators live directly in [kagenti.ts](../../web/src/hooks/mcp/kagenti.ts) (`getDemoAgents()` at line 70 with 8 agents across `prod-east`/`prod-west`/`staging`, `getDemoBuilds()`, `getDemoCards()`, `getDemoTools()`, `getDemoSummary()`).

## Props / Configuration

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `config` | `{ cluster?: string }` | `undefined` | Optional cluster filter ([KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx) lines 9–13), forwarded to `useKagentiAgents`, `useKagentiBuilds`, and `useKagentiTools` (lines 67, 74, 81). |

## UI States

- **Loading:** Driven by `useCardLoadingState` (`isLoading: isLoading && !hasAnyData`, lines 91–97), rendering a 3-tile skeleton (`SKELETON_TILE_COUNT = 3`, line 16) via `Skeleton` and `StatGrid`.
- **Empty:** Handled via `showEmptyState` from `useCardLoadingState`; when `demoWhenEmpty` is active, empty live responses fall back to `demoData` via `cacheFallback.ts`.
- **Error (tri-fan-out failure threshold):** `maxFailures = Math.max(agentFailures, buildFailures, toolFailures)` (line 89), with `isFailed: maxFailures >= FAILURE_THRESHOLD` (`FAILURE_THRESHOLD = 3`, line 15) — a tri-fan-out failure rule unique to this card.
- **Badges (both-sets membership):** `kagenti_status` is listed in both `demoDataCards` (~line 159) and `liveDataCards` (~line 183) in [cardRegistry.aiml.ts](../../web/src/components/cards/cardRegistry.aiml.ts), merged into `DEMO_DATA_CARDS` and `LIVE_DATA_CARDS` at [cardRegistry.index.ts](../../web/src/components/cards/cardRegistry.index.ts) lines 78–79. As a result, `CardWrapper` receives both `isDemoData: true` and `isLive: true` from the registry while the component separately reports `isDemoFallback` from its three hooks.

## Logic & Patterns

- **Component Structure ([KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx), 247 lines):**
  - **Metric tiles (lines 166–189):** Three `MetricTile` cards — Agents (with ready sub-label from `READY_AGENT_STATUSES = new Set(['Running', 'Ready'])`, line 19), MCP Tools, and Builds (with active sub-label from `ACTIVE_BUILD_STATUSES = new Set(['Building', 'Pending'])`, line 20).
  - **Framework distribution bars (lines 190–211):** Aggregates `a.framework` counts across agents, capped at `MAX_FRAMEWORKS = 4` (line 18).
  - **Cluster breakdown (lines 212–228):** Groups agent and tool counts per cluster (`{ agents, tools }`).
  - **Recent builds list (lines 229–240):** Sorts builds descending by `startTime` (lines 127–130) and caps at `MAX_RECENT_BUILDS = 5` (line 17).
- **Two `StatusDot` shapes in one suite:** Exported `StatusDot` ([KagentiStatusCard.tsx](../../web/src/components/cards/KagentiStatusCard.tsx) lines 29–36) uses semantic status tokens (`bg-status-success`, `bg-status-warning`, `bg-status-error`, `bg-status-neutral`) so themes can override colors (`#26093`). By contrast, the suite's private `StatusDot` in [KagentiLifecycleManager.tsx](../../web/src/components/cards/kagenti/KagentiLifecycleManager.tsx) line 45 takes a raw color value.

## Notes

- **i18n state:** The `kagenti` block in [en/cards.json](../../web/src/locales/en/cards.json) (line 1507) has **47 keys** shared across the suite. In [zh/cards.json](../../web/src/locales/zh/cards.json) (line 1210), only **25 of 47 keys** are present and **all 25 values are byte-identical English** (22 keys missing, including `mcpTools`, `builds`, `frameworks`, `clusters`, and `recentBuilds`; zero translated). Recorded per `#26314` without altering locale files in this documentation PR.
- **Tests:**
  - **Card unit tests:** [__tests__/KagentiStatusCard.test.tsx](../../web/src/components/cards/__tests__/KagentiStatusCard.test.tsx) (287 lines, 19 `it` blocks) covers rendering, `useCardLoadingState`, skeleton, empty state, demo/non-demo, the `#26093` semantic-token `StatusDot` regression, `config.cluster` pass-through, and data rendering (tile values, recent-build sorting and 5-cap, framework distribution, cluster breakdown, ready-only agent count, and active-builds sub-label). The earlier co-located `KagentiStatusCard.test.tsx` was retired into `__tests__/` in `#26470` (commit `f938eaa`).
  - **Hook & backend tests:** [kagenti.test.ts](../../web/src/hooks/mcp/__tests__/kagenti.test.ts) (35 tests across `useKagentiAgents`, `useKagentiBuilds`, `useKagentiCards`, `useKagentiTools`, `useKagentiSummary`) and [useKagenti.test.ts](../../web/src/hooks/__tests__/useKagenti.test.ts) (21 tests). Adjacent provider-side fetch/SSE behavior is tested in [kagentiProviderBackend.test.ts](../../web/src/lib/__tests__/kagentiProviderBackend.test.ts).
  - **E2E:** [ai-agents-deep.spec.ts](../../web/e2e/ai-agents-deep.spec.ts) (lines 92–135, 220–240) tests Kagenti tab visibility and API-500 fallback, with no content-level assertions on `KagentiStatusCard`.
- **Non-goals:** Divergences recorded above (no declarative config, title mismatch, missing `getDefaultCardSize` entry, dual `StatusDot` shapes, both-sets badge membership, and `zh` i18n gaps) are intentionally documented as-is rather than modified here.
