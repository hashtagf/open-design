# SpiffMeter Applied UI Kit

This folder is the applied interface kit for the SPIFFMeter design system (Apple). It
shows the design tokens working as real product surfaces and reusable components, mirroring
the source prototype `spiffmeter-skill-matrix.html`.

## Structure

- `index.html` — the applied **App** surface: **Sidebar** navigation, KPI row,
  competency matrix, and skills overview.
- `app.css` — shared shell + component styles (imports `../colors_and_type.css` and `../tokens.css`).
- `components/` — reusable component files:
  - `components/nav.html` — Sidebar navigation with active state and section labels.
  - `components/buttons.html` — primary / outline / ghost buttons at regular and small sizes.
  - `components/competency-matrix.html` — heatmap-style proficiency table with legend.
  - `components/rbac.html` — role badges and the access-control matrix.

## How to use

1. Import `../colors_and_type.css` and `../tokens.css` (or `app.css`) into any build.
2. Compose screens from `components/`; copy the `index.html` shell as your app frame.
3. Use the **InputBar** and **Composer** patterns from the assessment modal for any
   create / rate workflows (one primary action per group, higher contrast on hover).
4. Keep the accent budget to ~2 blue moments per screen; derive tints with
   `color-mix(in oklab, …)` — never new hex.

## Design notes

Based on the SPIFFMeter source prototype (Apple design system). Layout follows the
source's `tokens.css` spacing grid and radius tiers; colors and typography bind to
`colors_and_type.css`; interaction states follow `DESIGN.md` (hover brightens the
background, never dims foreground, global blue focus ring, disabled is the only
reduced-contrast state).
