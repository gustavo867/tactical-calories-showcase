# Tactical Calories

[Português](README.md) · **English**

**A food and hydration tracker built to keep working when the connection does not.**

Tactical Calories is a personal full-stack project: a responsive, installable web app for tracking meals, calories, macronutrients, water intake, and daily goals. It combines a React interface with a NestJS API and PostgreSQL, with a local replica and a durable queue for supported offline actions.

This repository presents the product and its engineering decisions. The application source code is maintained privately.

**React · Next.js · TypeScript · NestJS · PostgreSQL · Prisma · Zod · Oxlint · Playwright**

[LinkedIn](https://www.linkedin.com/in/gustavo-santana-83ba611a6/) · [GitHub](https://github.com/gustavo867)

## Quick demo

![Animated tour of the desktop and mobile Bento diary, sky-blue hydration, TACO and USDA search, offline status, history, and My foods](assets/demo/product-tour.gif)

A 24-second GIF assembled from actual Bento Moderno iOS redesign captures on `main`. This is a screen presentation, without simulated clicks or a continuous recorded session. [Sources and context](assets/demo/README.en.md).

## Latest promotion highlights (PR #162)

- **Design System and Bento Moderno iOS redesign (PR #160):** unified identity in `DESIGN.md` (*Direção C*), `Plus Jakarta Sans` typography, `#F1F5F2` canvas, borderless white Bento cards with soft shadows, sky-blue hydration card at the top (`+200 ml`, `+300 ml`, `+500 ml`), three inline `MacroTile` cards, mobile floating dock with `#111D16` active pill, and a `256 px` desktop sidebar across all screens.
- **Type-aware Oxlint and static architectural rules (PRs #161 and #163):** migrated ESLint to `.oxlintrc.json` + `oxlint-tsgolint` (`--type-aware --deny-warnings --report-unused-disable-directives`), targeted NestJS DI override (`emitDecoratorMetadata`), and `scripts/ci/check-static.ts` integrated into `bun run check`.
- **Consolidated functional baseline on `main` (v0.7.0–v0.7.2, #156, and #159):** 616-food local catalog (597 TACO + 19 curated USDA references), meal copy with selectable source date and meal alongside the yesterday shortcut, author editing for public foods, non-blocking diary startup with background session verification for local profiles, and incremental CI selection on `main`.

Updated against the product’s `main` on December 12, 2026, following the PR [#162](https://github.com/gustavo867/tactical-calories/pull/162) merge (commit `feb0202`). [Validation references and limits](docs/engineering.en.md#pr-162-reference).

## Architecture in 30 seconds

```mermaid
flowchart LR
    UI["React + Next.js / PWA"] <-->|"account replica and queue"| LOCAL[("IndexedDB")]
    UI <-->|"API and foreground synchronization"| API["NestJS"]
    API -->|"Prisma + transactions"| DB[("PostgreSQL")]
    API <-->|"identity"| AUTH["Supabase Auth / Google"]
```

The Service Worker caches static assets; IndexedDB persists account data and pending operations. NestJS verifies the session before applying operations in PostgreSQL. Initial preparation needs a connection, and synchronization runs while the app is open. [Full architecture](docs/architecture.en.md).

## Four key technical decisions

1. **Retry without duplication.** Stable IDs and receipts written in the same transaction as consumption allow a request with a lost response to be retried without recording the meal twice.
2. **Resolve conflicts explicitly.** Goal revisions and nutritional hashes detect remote changes; the interface preserves pending work for review, and historical entries retain the values used when recorded.
3. **Isolate each account's queue.** IndexedDB partitions, background session revalidation for local profiles, and expected-account checks prevent one account's pending work from being submitted through another account's session.
4. **Enforce Design System tokens and promote architectural rules to CI.** Semantic tokens in `DESIGN.md` and `globals.css` unify the UI through shared primitives, while type-aware Oxlint and `scripts/ci/check-static.ts` automatically enforce file line limits and frontend database/secret isolation in the pipeline.

[Engineering case studies and tests](docs/engineering.en.md).

[Product tour](#product-tour) · [Architecture](docs/architecture.en.md) · [Engineering challenges](docs/engineering.en.md) · [AI-assisted development](#ai-assisted-development)

## Why I built it

Recording a meal should remain possible through a connection failure. The engineering challenge is making local changes durable, reconciling them with an account later, and making the difference between “saved on this device” and “synced to your account” clear.

The project explores that problem end to end: browser persistence, API contracts, database transactions, conflict recovery, and automated browser tests.

## What the app does

- Tracks food intake, calories, macronutrients, hydration, meal notes, and goals that take effect from a chosen date.
- Searches a curated TACO and USDA food catalog and supports personal foods with private or explicitly shared visibility and author editing.
- Handles quantities in grams, servings, and custom household measures, with a review step for multi-food selections.
- Copies meals (via yesterday's meal shortcut or explicit source date and meal selection) and saves reusable favorite combinations while preserving the original nutritional values.
- Shows historical intake and the goals applicable to each day.
- Supports Google sign-in, immediate diary startup for active local profiles with background session verification, and installation as a Progressive Web App (PWA).
- Saves supported individual diary actions offline and synchronizes them after reconnection and account verification.

## Product tour

![Desktop Bento Moderno iOS diary showing calorie balance, sky-blue hydration card, macronutrients, and two-column meal cards](assets/screenshots/bento-dashboard-desktop.png)

The interface is in Brazilian Portuguese. The primary captures show the **Bento Moderno iOS** redesign generated from the static export of `main` (`feb0202`) with illustrative entries validated against the application schemas. See [screenshot notes](assets/screenshots/README.en.md) for provenance and context.

<table>
  <tr>
    <th>Mobile Bento diary</th>
    <th>Sky-blue hydration</th>
    <th>Offline persistence</th>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/bento-dashboard-mobile.png" width="260" alt="Mobile Bento diary with calorie balance, sky-blue hydration card with quick buttons, three MacroTile cards, and floating dock"></td>
    <td valign="top"><img src="assets/screenshots/bento-water-mobile.png" width="260" alt="Sky-blue Bento hydration screen with daily progress, quick-add buttons, and custom entry"></td>
    <td valign="top"><img src="assets/screenshots/bento-offline-mobile.png" width="260" alt="Profile screen showing offline status bar with local change saved on device awaiting synchronization"></td>
  </tr>
  <tr>
    <td>Calorie balance, one-tap hydration, and floating dock.</td>
    <td>Hydration tracking with quick buttons and custom input.</td>
    <td>Pending work stored locally until reconnection.</td>
  </tr>
</table>

<details>
<summary>More Bento Moderno iOS redesign screens (PR #162)</summary>

![Desktop Bento login screen with illustrative calorie, water, and macro preview next to Google sign-in](assets/screenshots/bento-login-desktop.png)

<table>
  <tr>
    <th>Food search</th>
    <th>USDA catalog</th>
    <th>Profile & sync</th>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/bento-search-mobile.png" width="260" alt="Mobile food search with floating search input and selection summary"></td>
    <td valign="top"><img src="assets/screenshots/bento-food-detail-mobile.png" width="260" alt="Mobile tilapia details with USDA FoodData Central SR Legacy attribution and per-100 g values"></td>
    <td valign="top"><img src="assets/screenshots/bento-profile-mobile.png" width="260" alt="Online profile showing completed sync bar, My foods, Favorite meals, and goals"></td>
  </tr>
</table>

![Desktop history screen with period filters and daily calorie bar chart](assets/screenshots/bento-history-desktop.png)

![Desktop My foods listing owned Private and Public items with author editing and deletion only on private items](assets/screenshots/bento-my-foods-desktop.png)

</details>

<details>
<summary>Earlier validation captures (v0.7.0: USDA catalog, yesterday’s meal copy, and offline entry)</summary>

<img src="assets/screenshots/catalog-tilapia-mobile.png" width="300" alt="Earlier validation capture: mobile tilapia details with USDA SR Legacy attribution and a nutritional preview for 50 g">

Preserved v0.7.0 validation captures (visual iterations prior to the Bento redesign): [Desktop version](assets/screenshots/catalog-tilapia-desktop.png) · [Desktop mustard](assets/screenshots/catalog-mustard-desktop.png) · [Mobile mustard](assets/screenshots/catalog-mustard-mobile.png) · [Favorite meals](assets/screenshots/favorite-meals-mobile.png).

![Earlier validation capture: lunch card offering the Copy yesterday’s meal action](assets/screenshots/copy-yesterday-desktop.png)

![Earlier validation capture: meal copy review showing lunch on October 1 as the source and October 2 as the destination](assets/screenshots/copy-yesterday-review-desktop.png)

![Earlier validation capture: food detail offering an individual offline entry](assets/screenshots/offline-food-entry-mobile.png)

</details>

## Architecture and stack

The frontend is a **static Next.js export**. NestJS owns authentication and the API on the same origin; PostgreSQL is accessed through Prisma. IndexedDB stores the local account replica and pending operations. A Service Worker caches the static application shell.

| Layer             | Technologies and responsibilities                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| Interface         | React, Next.js, TypeScript, and Bento Moderno iOS Design System (`DESIGN.md`, tokens, `Plus Jakarta Sans`) |
| Local persistence | IndexedDB; confirmed snapshots, pending operations, and account isolation                        |
| PWA               | Manifest and Service Worker; installable shell and offline startup after preparation             |
| API               | NestJS; session verification, authorization, validation, and synchronization endpoints           |
| Contracts         | Shared Zod schemas and TypeScript types for frontend and backend                                 |
| Data              | Prisma, PostgreSQL, versioned SQL migrations, transactions, and row-level security               |
| Identity          | Google OAuth through Supabase Auth, mediated by the backend                                      |
| Quality           | Oxlint + `oxlint-tsgolint` (type-aware), `check:static`, unit tests, HTTP integration, SQL, Playwright |
| Delivery          | Bun workspace, GitHub Actions; deployment configuration for Vercel and Supabase                  |

See the [architecture diagram and synchronization flow](docs/architecture.en.md).

## Testing and delivery

The private application includes tests for response loss and replay, account switching, expired sessions, goal and food-reference conflicts, IndexedDB write failures, concurrent tabs, and stale bootstrap responses. Locally and in CI, `bun run check` unifies type-aware Oxlint, `scripts/ci/check-static.ts`, `format:check`, and `typecheck`.

HTTP integration tests run against the NestJS API and an isolated PostgreSQL database with a local Auth fixture. Playwright exercises the exported frontend and API, with desktop, mobile, and WebKit mobile configurations. Mobile browser emulation does not establish physical iPhone coverage.

GitHub Actions applies conservative incremental selection (comparing `merge-base..checkout`) for both `staging` and `main` PRs. On `main`, selection decouples database/integration (`db`, including `db:complementary:check` and `db:dataset:check`) from focused Playwright groups (`skip`, `selected`, or `full` with safe `mobile-safari` intersection), falling back conservatively to full validation on shared or uncertain changes while manual runs (`workflow_dispatch`) retain the full suite. Documentation-only changes can skip application jobs; Bun download and Next.js build caches remain separate from the current build artifact. [References and `main` evidence](docs/engineering.en.md#pr-162-reference), without claiming measured savings.

## AI-assisted development

For this project, I used **AI-assisted development tools — including Codex and Antigravity —** for planning, implementation, debugging, and code review. The project also contains an agent orchestration workflow with scoped task briefs, file ownership, model selection, and review/verification requirements.

My responsibility is to define the product behavior, evaluate proposed changes, and validate the result against the application's contracts and tests. AI-generated changes go through the same review and verification requirements as other changes.

AI assistance is part of the development workflow. The application's documented features do not include model-based nutrition analysis or AI-generated dietary recommendations.

## Offline scope and trade-offs

- Initial sign-in and account preparation require a connection. After preparation, the local diary and synchronized food catalog can be used offline, and active local profiles open the diary immediately while the session is verified in the background.
- Supported individual actions use the persistent queue. Batch confirmation, household-measure registration, meal reuse, favorite-meal management, editing owned foods, and deletion/undo require a connection and prior synchronization of pending individual actions.
- Synchronization runs in the foreground after session verification. Closed-window background synchronization is not guaranteed.
- Pending data depends on browser storage; clearing or eviction can remove it.

## About this repository

This is a documentation and screenshot showcase, not a runnable application distribution. It contains no application source, credentials, private account records, or original Git history. Deployment configuration in the private project is not presented here as a verified public demo.

Created by [Gustavo Santana](https://github.com/gustavo867).
