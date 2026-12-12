# Screenshot notes

[Back to the showcase](../../README.en.md) · [Português](README.md)

## Bento Moderno iOS redesign captures (PR #162)

The `bento-*.png` captures show the updated **Direção C — Bento Moderno iOS** interface (PR [#160](https://github.com/gustavo867/tactical-calories/pull/160), promoted to `main` in PR [#162](https://github.com/gustavo867/tactical-calories/pull/162) at `feb0202b693e5e5cf41cedab1f6b4ac94deb576a`). They were captured in Playwright Chromium against the `frontend/out` static export matching `frontend/src` at that confirmed `main` commit, with local `/v1/*` responses supplying illustrative records validated by the application's Zod schemas.

All images were visually inspected before inclusion; no email addresses, credentials, or real account identifiers appear. For the offline capture (`bento-offline-mobile.png`), a `+300 ml` water action was queued locally on `/hoje` with `/v1/**` aborted and `navigator.onLine` set to `false`, followed by client-side navigation to `/perfil` showing the persistent status bar.

| Showcase file | Route and viewport | What it shows |
| --- | --- | --- |
| [bento-dashboard-desktop.png](bento-dashboard-desktop.png) | `/hoje` · `1280 × 860` | Bento sidebar (`256 px`), calorie balance, sky-blue hydration card, 3 `MacroTile` cards, and 2-column meals |
| [bento-dashboard-mobile.png](bento-dashboard-mobile.png) | `/hoje` · `390 × 844` | Calorie balance and hydration card with quick actions above the fold, 3 `MacroTile` cards, and floating dock + FAB |
| [bento-water-mobile.png](bento-water-mobile.png) | `/agua` · `390 × 844` | Sky-blue hydration progress, quick buttons, and custom amount input |
| [bento-search-mobile.png](bento-search-mobile.png) | `/buscar` · `390 × 844` | Floating search input, quick-calorie/favorite meal controls, and selection summary |
| [bento-food-detail-mobile.png](bento-food-detail-mobile.png) | `/alimentos` · `390 × 844` | USDA SR Legacy food details (*Tilápia*) and nutritional breakdown |
| [bento-profile-mobile.png](bento-profile-mobile.png) | `/perfil` · `390 × 844` | Synced status bar, *Meus alimentos* and *Refeições favoritas* cards, and daily goals form |
| [bento-offline-mobile.png](bento-offline-mobile.png) | `/perfil` (offline) · `390 × 844` | Status bar after an offline local action (*“Salvo neste dispositivo; aguardando sincronização. (1)”*) |
| [bento-login-desktop.png](bento-login-desktop.png) | `/login` · `1280 × 800` | Illustrative Bento preview of calories, water, and macros alongside Google sign-in |
| [bento-history-desktop.png](bento-history-desktop.png) | `/historico` · `1280 × 800` | Period/metric filters and daily calorie bar chart |
| [bento-my-foods-desktop.png](bento-my-foods-desktop.png) | `/meus-alimentos` · `1280 × 800` | Owned *Privado* and *Público* items with author editing and deletion limited to the private item |

## Earlier validation captures (v0.7.0 and prior iterations)

The historical captures below are preserved without visual edits to document earlier development and validation iterations. Navigation labels and visual styling belong to iterations prior to the Bento redesign.

| Showcase file | Source path in the private project | Content |
| --- | --- | --- |
| [daily-dashboard-desktop.png](daily-dashboard-desktop.png) | `docs/screenshots/meal-cards/desktop.png` | Daily dashboard prior to the Bento redesign |
| [meal-actions-desktop.png](meal-actions-desktop.png) | `docs/screenshots/issue-100-diario-desktop.png` | Copy meal, save favorite, meal notes, and water intake |
| [food-search-mobile.png](food-search-mobile.png) | `docs/validacao/issue-102/issue-102-busca-390.png` | Food search and selection summary |
| [favorite-meals-mobile.png](favorite-meals-mobile.png) | `docs/screenshots/refeicoes-favoritas/mobile.png` | Saved meal combination and management actions |
| [offline-food-entry-mobile.png](offline-food-entry-mobile.png) | `docs/evidence/issue-116-offline-mobile.png` | Offline individual entry alongside a selection requiring online confirmation |
| [catalog-tilapia-desktop.png](catalog-tilapia-desktop.png) | `docs/evidence/issue-133-ampliacao/tilapia-desktop.png` | Prepared tilapia, USDA attribution, and 50 g preview on desktop (v0.7.0) |
| [catalog-tilapia-mobile.png](catalog-tilapia-mobile.png) | `docs/evidence/issue-133-ampliacao/tilapia-mobile.png` | The same flow on mobile (v0.7.0) |
| [catalog-mustard-desktop.png](catalog-mustard-desktop.png) | `docs/evidence/issue-133/mostarda-desktop.png` | Prepared mustard with USDA attribution on desktop (v0.7.0) |
| [catalog-mustard-mobile.png](catalog-mustard-mobile.png) | `docs/evidence/issue-133/mostarda-mobile.png` | The same flow on mobile (v0.7.0) |
| [copy-yesterday-desktop.png](copy-yesterday-desktop.png) | `.codex/tmp/issue-132-shortcut.png`, PR #136 | Shortcut in the selected date’s lunch card (v0.7.0) |
| [copy-yesterday-review-desktop.png](copy-yesterday-review-desktop.png) | `.codex/tmp/issue-132-final.png`, PR #136 | Review with source October 1 and destination October 2, 2026 (v0.7.0) |
| [my-foods-desktop.png](my-foods-desktop.png) | `docs/validation/assets/issue-134.png` | Editing owned public and private items (v0.7.0) |

The source paths document provenance; the private repository is not required to view any image in this showcase. No source repository history, test reports, or user-data exports were copied. The images demonstrate application screens without establishing hosted deployment status, continuous interaction, or physical-device use.
