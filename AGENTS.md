# DiceMaker Contributor Notes

## Stack

DiceMaker is a static, framework-free browser application. It has no package installation, build step, or backend. Serve the repository over HTTP for local use because the browser loads bundled SVG files.

## Critical rules

1. Reuse TokenMaker components, layout conventions, icon handling, and attribution patterns whenever they fit. DiceMaker uses local standalone copies of the needed styles and icon assets; do not reintroduce a runtime dependency on `TokenMaker/`.
2. The D6 physical relationships are fixed: faces 1/6, 2/5, and 3/4 are opposite. Custom artwork must never change this mapping.
3. All active templates on a preview or exported PDF page must be centered horizontally and vertically based on the actual template count on that page.
4. Template quantities are constrained to the current page capacity. Recalculate this capacity after changing paper, orientation, gutter, margin, tabs, or die size.
5. Keep Fractal Symbols attribution in the page footer, license dialog, and printable PDF footer.
6. Keep user artwork serializable in saved project JSON. SVG uploads must be sanitized before insertion into the document.
7. Keep the app static and client-side. Do not add a server, telemetry, accounts, or a build dependency without explicit approval.
8. Keep the guided tutorial aligned with the actual UI and workflow. It is implemented in `app.js` with TokenMaker-style spotlight and callout classes supplied by `tokenmaker-base.css`.
9. Theme changes must go through `setTheme()` and the canonical tokens; the `body.dark` class is legacy compatibility only. Test new panels, menus, dialogs, previews, and exports in light and dark appearance.

## Key files

- `index.html` — application markup; links `styles.css`, then `tokenmaker-base.css`, then `tokenmaker-overrides.css` (all versioned `?v=YYYYMMDD` — keep that order: dice rules → TokenMaker base → library mappings)
- `app.js` — editor state, SVG rendering, D6-template layout, project save/load, and exports
- `styles.css` — DiceMaker-specific rules on the shared design-standard tokens
- `tokenmaker-base.css` — local copy of TokenMaker's adopted design-standard stylesheet; carries the canonical token block, shared component classes, tutorial/related-sites styling, and the a11y utilities (skip link, sr-only, forced-colors, reduced-motion). Refresh it from `tokenmaker/styles.css` when the portfolio standard changes.
- `tokenmaker-overrides.css` — maps the D6 icon grid onto TokenMaker's library components (`#categories` scroller, `#icon-grid`, 46px `.icon-card` thumbnails)
- `icon-manifest.js` — generated icon metadata; do not hand-edit
- `assets/icons/` — runtime Fractal Symbols artwork and upstream license files
- `favicon.svg` — DiceMaker browser icon
- `ATTRIBUTION.md` — artwork attribution details

## Tutorial maintenance

The guided tutorial is intentionally a UI tour, not a static help dialog. Each step names a live selector and design/build workspace. If markup or workflow changes, verify every tutorial target still exists and update the title and copy in the `tutorialSteps` collection in `app.js`.

## Appearance maintenance

`setTheme()` in `app.js` is the single theme entry point. It synchronizes the saved DiceMaker preference, the `html[data-theme]` value that drives the shared design-standard tokens, `color-scheme`, the `theme-color` meta, and the legacy `body.dark` compatibility class. All theming now flows through the canonical tokens in `tokenmaker-base.css` — put DiceMaker-only dark adjustments in `styles.css` under `html[data-theme="dark"]` only when a token cannot express the change; do not add isolated dark-mode behavior that bypasses `setTheme()`.

## Design standard (adopted 2026-12-11)

- DiceMaker adopts the Gonzhome PnP Design Standard (portfolio root
  `DESIGN-STANDARD.md`; reference implementation `card_extractor/`) together
  with TokenMaker, per the shared-conventions pairing.
- `tokenmaker-base.css` is now a copy of TokenMaker's adopted stylesheet and
  is **linked directly** from `index.html` (the old `@import` inside
  `tokenmaker-overrides.css` made the cascade implicit). Cascade order is
  explicit: `styles.css` → `tokenmaker-base.css` →
  `tokenmaker-overrides.css`.
- The old local palette (`--paper/--panel/--line/--brand`, unused orange
  `--accent`, `--shadow`) and the Inter webfont stack are gone; rules use the
canonical tokens (`--ink`, `--panel-border`, `--accent`, `--accent-solid`,
  `--surface-*`, `--stage-grid`, radii 12/9/8/7, `--mono`). Weights are
  limited to 400/500/600/700. The violet license badge is flat
  `--accent-solid`; the die preview and sheet stage use the functional
  `--stage-grid` canvas treatment.
- Header is the family sticky translucent frame (blur reserved for it);
  safe-area insets on header and footer; no hover-lift (hover = border/color;
  `:active`-free flat buttons use `--accent-solid-hover`).
- Stale-CSS resilience: generated icon thumbnails carry
  `width="46" height="46"`, die/net thumbnails `width="52" height="52"`, and
  `#face-preview` is sized 300×300 (CSS overrides all of them). Keep these
  attributes when editing the render templates.
- Accessibility: skip link → `#main-content`, hardened theme bootstrap in
  `index.html`, `sr-only` focusable file inputs (instead of `hidden`),
  `role="img"` on both preview SVGs, numeric inputs in `--mono`.
- Responsive breakpoints align with the base: the dice stylesheet's
  full-width settings panel and build-sheet placement kick in at 1280px,
  matching the base's two-column switch for `.designer-grid`/`.sheet-grid`.
- No eyebrow kickers: panel titles are plain `<h2>`s (family pattern;
  swept 2026-12-11b, `styles.css`/`tokenmaker-base.css` at `?v=20261211b`).

## Checks

Run before a commit:

```bash
node --check app.js
```

## Registry & provenance rule (portfolio-wide)

Personal project — completely separate from Apple work.

- `.npmrc` pins `registry=https://registry.npmjs.org`. Never let the work machine's default npm mirror end up in `package-lock.json`; GitHub Actions can't reach it and CI fails with `ENOTFOUND`.
- Audit before pushing: `../scripts/check-registry.sh` (add `--fix` to normalize).
- No work credentials, internal hostnames, proprietary assets, or confidential material in this repo.
