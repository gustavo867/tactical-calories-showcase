# Engineering case studies

[Back to the showcase](../README.en.md) · [Português](engineering.md)

These cases explain implementation decisions in the private application. Test references identify existing coverage; they are not a claim that those suites were rerun while preparing this documentation.

## 1. Retrying a successful request without recording a meal twice

**Failure scenario.** PostgreSQL commits an offline food entry, but the connection drops before the browser receives the response. The browser still has the pending operation and cannot safely infer whether it succeeded.

**Decision.** Keep a stable `operationId` and preserve the original payload across retries. The database stores a receipt scoped to the authenticated account in the same transaction as the mutation. Repeating the same operation returns a replay acknowledgment and current state. Reusing its identifier with a different payload returns an idempotency conflict.

Batch and meal-registration flows use stable `attemptId` values. When a response may have been lost, the interface retains the original attempt for replay before permitting a new edited submission. Batch confirmation is transactional: all items are recorded together or none are.

**Why it matters.** A timeout becomes recoverable without requiring the user to guess whether another click will double their intake. This provides idempotent effects on replay; it does not assume the network delivers requests exactly once.

**Existing coverage.** `frontend/e2e/offline-sync.spec.ts`, backend HTTP flows, and SQL receipt tests exercise lost responses and replay. Batch/meal flows also test repeated attempts and changed payloads.

## 2. Resolving conflicts without rewriting nutritional history

**Failure scenario.** A user changes goals offline while another device updates them online. Separately, an offline food entry may refer to nutritional values that have changed before synchronization.

**Decision.** Goal operations carry a base revision; catalog-based consumption carries a nutritional hash. The server reports `goals_conflict` or `food_changed` with current state. The client preserves the pending operation and pauses sending for a decision. Goal recovery offers discard or application from today; nutritional recovery compares the values originally used with the current reference.

Recorded consumption also retains its nutritional snapshot and, where available, an immutable calculation basis. Later catalog edits do not recalculate past intake. Missing macronutrients remain unknown rather than being converted to zero.

**Trade-off.** Explicit recovery adds UI and domain logic. It preserves the meaning of the user's record instead of hiding a change behind a successful synchronization indicator.

**Existing coverage.** `frontend/e2e/offline-conflicts.spec.ts` exercises goal recovery, changed references, and unavailable foods. Quantity and nutrition-precision suites cover calculations and preserved historical values.

## 3. Keeping browser state correct across tabs and delayed responses

**Failure scenario.** Two tabs send pending work simultaneously, or an old bootstrap request finishes after a newer mutation has already been acknowledged. A user may also create another local action while a request is in flight.

**Decision.** Serialize senders with Web Locks or an IndexedDB lease, and notify peers with BroadcastChannel. Store a confirmed-state version and reject stale bootstrap writes. Apply acknowledgments transactionally and rebuild the visible projection from the current pending queue, not the queue that existed when the request began.

**Trade-off.** The local store needs explicit state transitions, version checks, and recovery logic. The benefit is preserving both newer confirmed data and newly created pending work.

**Existing coverage.** `frontend/e2e/offline-bootstrap-race.spec.ts` covers stale bootstrap responses. `frontend/e2e/offline-sync.spec.ts` covers the lease fallback and actions created during a request. Unit tests target the lock, sync loop, and projection.

## 4. Preserving pending work without crossing account boundaries

**Failure scenario.** Account A has pending changes when its session expires. The next person signs in as account B on the same browser.

**Decision.** Partition local data by account, revalidate the session before sending, and include the expected account on requests. Keep account A's pending queue for account A rather than submitting it through account B's session. A `401` requests reauthentication without deleting pending actions. Local sign-out deactivates local access without claiming to have revoked the remote session.

When an active local profile already exists on the device, the diary opens immediately and verifies the session in the background (PR [#156](https://github.com/gustavo867/tactical-calories/pull/156)), avoiding blocking on an initial verification screen.

**Trade-off.** Identity, local access, and network session state require separate handling. Browser storage is still subject to clearing and eviction; retaining a queue is not a permanent backup guarantee.

**Existing coverage.** `frontend/e2e/offline-accounts.spec.ts` covers session expiry, account switching, and resuming work with the original account. HTTP and SQL tests cover authorization boundaries.

## 5. Adding sources and author editing without losing historical references

**Problem.** Adding another catalog source can cause code collisions or change existing IDs. Allowing authors to edit shared foods also requires separating the current reference from the values actually consumed in the past.

**Decision.** Preserve all 597 TACO IDs and add 19 USDA references through new migrations, retaining stable global identity, textual source-specific codes, and provenance. Checking batches against the official archive, including checksum and nutrients, makes verification reproducible without a runtime external lookup. TBCA was not incorporated.

Editing owned private and public foods retains ID and visibility, with author authorization. The current reference serves new entries; historical snapshots and calculation bases remain intact. Public deletion remains blocked. If an offline consumption refers to a food that changed, the conflict requires review rather than silent replacement.

**Existing coverage.** `additional-catalog.spec.ts` and `catalog-expansion.spec.ts` verify tilapia, mustard, attribution, proportional calculations, and the updated offline catalog. HTTP and SQL integration verify authorship, IDs, and history; `public-food-management*.spec.ts` cover editing, recovery, conflict, and synchronization.

## 6. Incremental CI selection on `staging` and `main` beyond the import graph

**Problem.** Compiled schemas, dynamic imports, and migrations enumerated through the file system create dependencies that import-based selection may miss. At the same time, running the entire database and Playwright matrix for isolated changes to `main` slows down validation unnecessarily.

**Decision.** For both `staging` and `main` (PRs [#151](https://github.com/gustavo867/tactical-calories/pull/151), [#152](https://github.com/gustavo867/tactical-calories/pull/152), and [#153](https://github.com/gustavo867/tactical-calories/pull/153)), `scripts/ci/select.ts` compares `merge-base..checkout`:

- **Unit tests (`--changed=<mergeBase>`):** isolated changes in `frontend/` or `backend/` run only affected tests in that workspace; changes in `packages/schemas/`, `supabase/`, files with dynamic `import()`, `api/`, lockfiles, deletions, or renames outside `docs/` expand to all unit suites (`full`).
- **Decoupled database and integration checks (`db`):** on `main`, `db=true` (running `db:dataset:check`, `db:complementary:check`, `prepare-test-db`, `test:db`, and `test:backend`) activates only when changes affect `backend/`, `api/`, `packages/schemas/`, `supabase/`, configs, or conservative fallback paths.
- **Focused Playwright groups and intersection:** changes in UI primitives/styles, CI scripts, or isolated product areas select focused groups in `scripts/ci/e2e-groups.ts` and `scripts/ci/e2e-map.ts`, scheduling `mobile-safari` only when intersecting its `testMatch` list and falling back conservatively to `e2e.mode="full"` for cross-cutting changes. Pure documentation edits can skip application jobs, and manual runs (`workflow_dispatch`) keep the full suite as an escape hatch.

The project also enables Bun 1.4.4’s global dependency store with `linker = "isolated"` and `globalStore = true`, sharing eligible packages across projects and worktrees. The global download cache (`~/.bun/install/cache`) does not replace `bun install --frozen-lockfile`, and the intermediate Next.js cache is separate from the static artifact (`frontend/out/`) built in the current run. The `Validar aplicação` gate (`scripts/ci/gate.ts`) accepts skipped jobs only when planned and rejects failures, cancellations, or missing jobs. No measured time or cost savings are published here.

## 7. Migrating ESLint to Oxlint and promoting architectural rules to static checks

**Problem.** Architectural and readability rules kept only in Markdown (`AGENTS.md`, `docs/backend-architecture.md`, `docs/agents/domain.md`) relied on manual review and could regress across PRs, while four separate ESLint configurations duplicated maintenance.

**Decision.** In PR [#161](https://github.com/gustavo867/tactical-calories/pull/161), ESLint was replaced by a single root configuration (`.oxlintrc.json`) running **Oxlint + `oxlint-tsgolint`** (`--type-aware --deny-warnings --report-unused-disable-directives`), paired with `scripts/ci/check-static.ts` under the unified `bun run check` script (`lint`, `check:static`, `format:check`, `typecheck`):

- **Via Oxlint:** `max-lines` (500 physical lines across the monorepo, including `backend/` and `api/`), `max-depth` (4), `no-else-return`, `no-lonely-if`, `consistent-type-imports`, and `no-restricted-imports` blocking `@supabase/*`, `@prisma/*`, `prisma`, and `pg` inside `frontend/src/**`.
- **Via `scripts/ci/check-static.ts` (with unit tests in `scripts/ci/`):** 500-physical-line cap on `.sql` migrations, `.py` scripts, and `.css` files; single root `CONTEXT.md`; no `DIRECT_URL` in runtime (`backend/src`, `api`, `frontend/src`); no server/database/Supabase environment variables in `frontend/src`; and no remaining `eslint-disable` directives.

**Real trap caught in CI.** Enabling `typescript/consistent-type-imports` rewrote imports of NestJS DI-injected service classes in `backend/src/**` to `import { type ... }`. Because `backend/tsconfig.json` uses `emitDecoratorMetadata: true`, TypeScript erased those imports in emitted JavaScript and the NestJS container failed on boot while resolving `design:paramtypes`. PR [#163](https://github.com/gustavo867/tactical-calories/pull/163) fixed this with a targeted override disabling `typescript/consistent-type-imports` only for `backend/src/**/*.ts`, restoring value imports across the 19 affected backend files while keeping the rule strict elsewhere and verifying real boot of `backend/dist/application.js`.

## 8. Redesigning all screens (Bento Moderno iOS) without breaking domain, accessibility, or E2E

**Problem.** Unifying ten routes under a new visual identity (*Direção C — Bento Moderno iOS*) carries high risk of silent regressions across calculations, accessibility, touch targets, and offline navigation flows.

**Decision.** In PR [#160](https://github.com/gustavo867/tactical-calories/pull/160), tokens, typography, and component mappings were documented in `DESIGN.md`, colors and shadows centralized in `globals.css` (`--shadow-bento`, `--shadow-bento-sm`) and `Plus Jakarta Sans` in `layout.tsx`, and the redesign applied through shared primitives (`Button`, `Card`, `Input`, `Progress`, `Badge`, `MacroTile`) without changing Zod contracts, the IndexedDB store, or domain rules.

**E2E alignment.** PRs [#164](https://github.com/gustavo867/tactical-calories/pull/164), [#165](https://github.com/gustavo867/tactical-calories/pull/165), [#166](https://github.com/gustavo867/tactical-calories/pull/166), and [#167](https://github.com/gustavo867/tactical-calories/pull/167) updated Playwright specs for the new layout and accessibility invariants: updated home section order (`Água` → `Macronutrientes` → `Refeições`), 3-column `[data-slot="macro-tile"]` checks, floating mobile dock geometry, click coordinates inside `rounded-[22px]` (`x: 24`) and `boxShadow` hover checks, `/login` preview `"1.450,00"`, light/dark `>= 4.5` contrast checks for the borderless `Input` (`tone="card"`), and waiting for trigger visibility after `page.reload()` before `setOffline(true)` to avoid a background snapshot race in `mobile-safari`.

## Validation strategy

| Layer | What it verifies |
| --- | --- |
| Type-aware lint and static checks | Oxlint (`oxlint-tsgolint`), line-count caps, import/env boundaries, `format:check`, and `typecheck` via `bun run check` |
| Shared-contract and frontend unit tests | Zod schemas, queue transitions, projection, locking, error classification, and calculation behavior |
| Backend HTTP integration | NestJS (including DI boot), verified identity, authorization, Prisma, and PostgreSQL behavior together |
| SQL integration and catalog checks | Domain invariants, account boundaries, transactions, receipts, `db:dataset:check`, and `db:complementary:check` |
| Playwright | User-visible flows through the static frontend and API, including offline behavior, contrast, and recovery paths |
| GitHub Actions | Incremental selection on `staging` and `main` (with conservative fallback) and full manual validation (`workflow_dispatch`) |

Integration tests use an isolated PostgreSQL database. The local Auth fixture replaces the external identity provider, not the food catalog or application database. Browser tests include desktop, mobile Chromium, and mobile WebKit configurations; individual cases may be browser-specific.

The showcase intentionally avoids unverified latency claims, coverage percentages, production availability claims, and fixed passing-test counts. Those need dated execution evidence from the relevant application revision.

## PR 162 reference

Verified through `gh` on December 12, 2026: the latest promotion merged into `main` is PR [#162](https://github.com/gustavo867/tactical-calories/pull/162), at commit `feb0202b693e5e5cf41cedab1f6b4ac94deb576a`. In the pipeline run on pre-merge HEAD `aedef0d7dcf9383ac85f16229d3c657d03e0ba62` ([run 48912254817](https://github.com/gustavo867/tactical-calories/actions/runs/48912254817)):

- **Passed:** `Selecionar verificações`, `Validações de base` (type-aware Oxlint, `check:static`, `format:check`, `typecheck`, unit tests, build, `db:dataset:check`, `db:complementary:check`, SQL tests, and HTTP integration), and `Playwright mobile-safari`. `Supabase Preview` was skipped by configuration.
- **Isolated failure observed:** `Playwright desktop` (283 passed, 49 skipped, 1 failed) and `Playwright mobile` (303 passed, 29 skipped, 1 failed) failed solely on one assertion in `e2e/pwa-installation.spec.ts` still expecting the legacy `#08783f` `<meta name="theme-color">` value after PR #160 updated the primary color to `#168049`, causing the `Validar aplicação` gate to fail on that run.

This is dated evidence, not CI rerun in the showcase or manual validation of a hosted deployment.

- Promotion and included deliverables: PRs [#160](https://github.com/gustavo867/tactical-calories/pull/160), [#161](https://github.com/gustavo867/tactical-calories/pull/161), [#162](https://github.com/gustavo867/tactical-calories/pull/162), [#163](https://github.com/gustavo867/tactical-calories/pull/163), [#164](https://github.com/gustavo867/tactical-calories/pull/164), [#165](https://github.com/gustavo867/tactical-calories/pull/165), [#166](https://github.com/gustavo867/tactical-calories/pull/166), and [#167](https://github.com/gustavo867/tactical-calories/pull/167).
- Intermediate `main` promotions between v0.7.0 and PR #162: [#148](https://github.com/gustavo867/tactical-calories/pull/148) (v0.7.1), [#152](https://github.com/gustavo867/tactical-calories/pull/152) (v0.7.2, combining #150, #151, and #153), [#156](https://github.com/gustavo867/tactical-calories/pull/156), and [#159](https://github.com/gustavo867/tactical-calories/pull/159).
- Documentation and configuration inspected at the confirmed revision: `README.md`, `DESIGN.md`, `.oxlintrc.json`, `scripts/ci/check-static.ts`, `docs/ci.md`, and `AGENTS.md`.

## Earlier reference: v0.7.0

Verified through `gh` on November 8, 2026: v0.7.0 was merged into `main` as `8f5a586480bca3ac2c049ad40b0c7d7531c4a734`, with full validation passing in [run 42449310809](https://github.com/gustavo867/tactical-calories/actions/runs/42449310809) (pre-merge HEAD `f9768bb44837b078e95757bc13ab4fbca05adb87`).

- Features: PRs [#135](https://github.com/gustavo867/tactical-calories/pull/135), [#136](https://github.com/gustavo867/tactical-calories/pull/136), and [#137](https://github.com/gustavo867/tactical-calories/pull/137).
- CI: PRs [#139](https://github.com/gustavo867/tactical-calories/pull/139) and [#140](https://github.com/gustavo867/tactical-calories/pull/140).
- Promotion and fixes: PRs [#142](https://github.com/gustavo867/tactical-calories/pull/142), [#143](https://github.com/gustavo867/tactical-calories/pull/143), [#144](https://github.com/gustavo867/tactical-calories/pull/144), and [#145](https://github.com/gustavo867/tactical-calories/pull/145).
- Documentation consulted at the confirmed commit: `README.md`, `docs/backend-architecture.md`, `docs/ci.md`, `docs/validation/issue-133-ampliacao.md`, `docs/validation/issue-134.md`, `docs/validation/pr-142.md`, and `docs/validation/pr-142-draft-concurrency.md`.
