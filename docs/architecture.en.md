# Architecture

[Back to the showcase](../README.en.md) · [Português](architecture.md)

The application separates the static interface, local replica, authenticated API, and database. Offline persistence is explicit application logic; it does not rely on caching authenticated API responses.

```mermaid
flowchart TB
    subgraph Device["Browser / installed PWA"]
        UI["React + Next.js static export"]
        SW["Service Worker: static shell only"]
        DB[("IndexedDB: account replica + queue")]
        SYNC["Foreground synchronization"]
        UI -->|"supported local actions"| DB
        SW -->|"cached application assets"| UI
        DB <-->|"read pending / apply confirmation"| SYNC
    end

    UI -->|"same-origin HTTPS API"| API["NestJS API"]
    SYNC -->|"verify session, bootstrap, send mutations"| API
    API <-->|"Google OAuth / verify identity"| AUTH["Supabase Auth"]
    API --> PRISMA["Prisma: transaction-scoped verified identity"]
    PRISMA --> PG[("PostgreSQL: SQL functions, RLS, receipts")]
    CONTRACTS["Shared Zod schemas + TypeScript types"] -.-> UI
    CONTRACTS -.-> API
```

## Responsibilities

**Frontend.** Next.js exports static files rather than running server-side session handlers. The browser uses the same-origin NestJS API for authenticated operations. The interface distinguishes local persistence from remote confirmation. Static boundaries in Oxlint and `scripts/ci/check-static.ts` prevent `frontend/src` from importing `@supabase/*`, `@prisma/*`, `prisma`, or `pg`, or referencing server and database environment variables.

**Local replica.** IndexedDB holds confirmed state, the authorized food catalog, and pending operations in account-specific partitions. The displayed state projects pending actions over confirmed data. The multi-food selection draft is separate: it can be recovered locally but is not itself a queued consumption or a cross-device draft.

**Service Worker.** The worker caches application assets. Authenticated API responses and OAuth traffic are excluded from its cache; account data is managed by the replica instead.

**Backend.** NestJS handles Google OAuth through Supabase Auth and verifies identity before accessing account data. Authentication tokens remain in HTTP-only cookies; browser JavaScript receives a minimal account profile. Shared Zod contracts validate exchanged data.

**Database.** Prisma opens transactions with identity claims derived from the verified session. SQL functions enforce domain rules and perform transactional mutations, with row-level security protecting account-owned data. The browser does not connect directly to PostgreSQL, and static checks forbid `DIRECT_URL` inside runtime source trees (`backend/src`, `api`, `frontend/src`).

## Design System and interface architecture (Bento Moderno iOS)

In PR [#160](https://github.com/gustavo867/tactical-calories/pull/160) (promoted to `main` in PR [#162](https://github.com/gustavo867/tactical-calories/pull/162)), the entire visual layer was unified under the Design System documented in `DESIGN.md` (**Direção C — Bento Moderno iOS**) and synchronized with `frontend/src/styles/globals.css` and `frontend/src/app/layout.tsx`:

- **Semantic tokens and typography:** soft sage background (`#F1F5F2`), borderless white Bento cards (`#FFFFFF`) with diffuse shadows (`--shadow-bento` and `--shadow-bento-sm`), high-contrast text and active pills (`#111D16`), primary action (`#168049`) and secondary surface (`#E4F2EA` / `#168049`), sky-blue hydration accent (`#E8F4FD` / `#124C80`), and dedicated macronutrient hues (`Proteínas #168049`, `Carboidratos #E5940A`, `Gorduras and Água #1E78C8`). `Plus Jakarta Sans` is loaded via `next/font/google` (self-hosted in the static export) with `tabular-nums` on all numeric readouts.
- **Primitives and navigation:** shared components in `frontend/src/components/ui/` (`Button`, `Card` with `tone="water"`, `Input` with `tone="card"` and `tone="water"`, `Progress` per macro, `Badge`, and `MacroTile`), shared brand mark (TC symbol + capybara + wordmark), mobile floating dock with `#111D16` active pill and green search FAB (`52 × 52`), and a `256 px` desktop sidebar.
- **Mobile-first (`390 px`) and desktop (`1280 px`) ergonomics:** on mobile, the **Hoje** screen places calorie balance and the sky-blue hydration card (with one-tap `+200 ml`, `+300 ml`, and `+500 ml` shortcuts) above the fold, followed by three inline `MacroTile` cards and meal cards; on desktop, calorie balance and hydration sit side by side next to the `256 px` sidebar, with meals arranged in two columns.
- **Separation of visual layer and domain:** the redesign covered `/login`, `/hoje`, `/buscar`, `/alimentos`, `/adicionar`, `/agua`, `/historico`, `/perfil`, `/meus-alimentos`, and `/refeicoes-favoritas` while preserving Zod contracts, IndexedDB persistence, authorization rules, and accessibility selectors.

## A supported offline action

1. After online account preparation, the user records an individual diary action without a connection. When an active local profile already exists on the device, the diary opens immediately and verifies the session in the background (PR [#156](https://github.com/gustavo867/tactical-calories/pull/156)), avoiding a blocking loading screen.
2. An IndexedDB transaction persists the operation under that account. The local projection makes it visible; a failed write does not report a successful save.
3. On reconnection, focus, application opening, or a manual request, the sender acquires the account's synchronization lock and revalidates the session.
4. Pending operations are sent in order with their original identifiers and payloads.
5. PostgreSQL applies an operation and writes its receipt in one transaction, or returns a recoverable conflict.
6. On acknowledgment, the client removes only the acknowledged operation, updates confirmed state, and projects the remaining queue, including actions created while the request was in flight.

The server checks the expected account as well as the session. An expired session preserves pending work for reauthentication; switching accounts does not move that work to the new account.

## Concurrency and recovery

Web Locks coordinate synchronization across tabs. Where unavailable, an IndexedDB lease provides a fallback. BroadcastChannel tells peer tabs to reread state. These client mechanisms reduce concurrent sends; database receipts enforce replay safety even when the client retries.

Bootstrap responses are validated and checked against the captured confirmed-state version before being stored. A stale response arriving after a newer acknowledgment cannot overwrite that newer confirmed snapshot.

Conflicts in goal history or nutritional references pause the queue for explicit resolution. They are not resolved by silently replacing one version with another.

## Catalog and reference identity

v0.7.0 preserves all 597 TACO foods and IDs and adds 19 curated USDA SR Legacy references, totaling 616. Additive migrations retain each food’s global ID, while the `source_key` and textual `source_id` pair distinguishes codes across sources. Food details display attribution, and provenance metadata allows the batches to be checked against the official USDA archive. TBCA remained research, with no data incorporated.

Search and recording do not call an external nutrition API. The API delivers the complete authorized catalog through bootstrap; new foods change `catalogRevision` and enter the replica after synchronization. The synchronized catalog is searchable offline, without expanding the supported offline write actions.

## Reuse, editing, and authorship without changing the past

In addition to the “Copy yesterday’s meal” shortcut from the destination card, the review flow lets users choose both the source date and source meal (PR [#152](https://github.com/gustavo867/tactical-calories/pull/152)), reusing explicit source/destination confirmation and historical snapshots; opening or canceling creates no consumption, and canceling restores focus to the trigger. Removing an item from a meal keeps the meal modal open with Undo/Retry notices inside the dialog (PR [#148](https://github.com/gustavo867/tactical-calories/pull/148)), and editing an existing food entry initially focuses the **Quantity** field when present (PR [#159](https://github.com/gustavo867/tactical-calories/pull/159)).

“My foods” lists active private and public foods created by the account. Backend and database authorization restrict editing to the author while preserving ID and visibility. Public edits update the reference for new consumption without recalculating previous entries or nutritional calculation bases; public foods cannot be deleted. This flow requires a connection and prior synchronization of pending work. References changed before a consumption sync still use explicit `food_changed` recovery.

## Hosting boundary

The private project has deployment configuration for serving the exported frontend and NestJS API on Vercel, with Supabase providing Auth and PostgreSQL. This diagram describes the application design. It does not certify the state of a hosted deployment, OAuth configuration, or production cache headers.
