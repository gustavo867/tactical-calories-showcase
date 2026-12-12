# Animated product tour

[Back to the showcase](../../README.en.md) · [Português](README.md)

[product-tour.gif](product-tour.gif) presents six frames composed from the Bento Moderno iOS captures on `main` (PR [#162](https://github.com/gustavo867/tactical-calories/pull/162)), totaling 24 seconds (4 seconds per frame) with automatic looping. Frame titles are in Portuguese and English.

1. Desktop Bento diary: `assets/screenshots/bento-dashboard-desktop.png`.
2. Mobile-first Bento diary and sky-blue hydration: `assets/screenshots/bento-dashboard-mobile.png` and `assets/screenshots/bento-water-mobile.png`.
3. TACO + USDA catalog search and food details: `assets/screenshots/bento-search-mobile.png` and `assets/screenshots/bento-food-detail-mobile.png`.
4. Account-isolated offline persistence and sync status: `assets/screenshots/bento-offline-mobile.png` and `assets/screenshots/bento-profile-mobile.png`.
5. Consumption chart and daily goal history: `assets/screenshots/bento-history-desktop.png`.
6. My foods (private and public items): `assets/screenshots/bento-my-foods-desktop.png`.

The GIF presents local screenshots generated against the static export of `main` (`feb0202b693e5e5cf41cedab1f6b4ac94deb576a`) rather than a continuous recorded session. It contains no simulated clicks or fabricated state transitions. See the [source notes and full PNGs](../screenshots/README.en.md).

The animation is 960 × 720 pixels, uses `Plus Jakarta Sans`, and frames the full screens without altering interface values or controls. Each frame was rendered in Playwright Chromium, quantized per frame to a 256-color palette via median-cut, and encoded as GIF89a with LZW compression; all six decoded frames were inspected after encoding.
