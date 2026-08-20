# SPIFFMeter Design System (Apple)

A reusable Open Design package distilled from the **SPIFFMeter** prototype — a dense,
data-first competency-management tool built on Apple's precision editorial language. Light chrome,
one action blue (`#0071e3`), a neutral ramp, heatmap-style proficiency matrix, and
RBAC access control.

## Product Overview

SPIFFMeter is an internal competency-management application that helps organizations run
assessment cycles, map skills to job roles, and rate people against a 5-level
proficiency scale. Its primary surfaces are the sign-in screen, team skill matrix,
team roster, skills library, insights, assessment cycles, and an access-control
(RBAC) matrix. The product is built as a dense, data-first tool where restrained
Apple-derived chrome lets the matrix and metrics carry the visual weight; it is designed
to make team growth a plan rather than a guess.

## Source evidence

Derived from the copied source project (id `1a73c3fd-…`). Primary evidence:

- `spiffmeter-skill-matrix.html` — the full interactive prototype (preserved source).
- `assets/screenshot-matrix.png` — real capture of the running skill matrix.
- `context/` — source context + provenance notes.

See `context/provenance.md` for the full file-by-file mapping.

## Package contents

```
DESIGN.md             Canonical system rules (context, color, type, spacing, layout, components, motion, voice, anti-patterns)
README.md            This file
SKILL.md            Agent-facing usage instructions (invocable skill)
colors_and_type.css   Reusable color + typography tokens (source-locked)
tokens.css          Spacing, radius, elevation, motion, layout tokens
assets/            Preserved brand assets (logo mark, app icon, avatar palette, screenshot)
build/             Runtime UI icon set + wordmark
fonts/FONTS.md     Apple system type stack contract
preview/           Focused review cards (see manifest below)
ui_kits/app/       Applied interface kit (index + component files)
context/           Source context and provenance
```

## Preview manifest

Review cards under `preview/` (first ones to inspect):

1. `preview/colors-primary.html` — core palette swatches.
2. `preview/colors-role.html` — semantic color roles and usage.
3. `preview/typography-specimens.html` — display / body / mono scale.
4. `preview/spacing-tokens.html` — spacing grid, radius tiers, elevation, motion.
5. `preview/components-buttons.html` — buttons, tabs, chips, level selector.
6. `preview/components-matrix.html` — KPI cards, competency matrix, legend, progress bars.
7. `preview/components-nav-rbac.html` — sidebar nav, role badges, RBAC checks.
8. `preview/brand-assets.html` — preserved logos / icon set (loads files from `assets/` + `build/`).
9. `preview/applied-ui-surfaces.html` — login, KPI row, modal surfaces.

## How to use

1. Copy `colors_and_type.css` + `tokens.css` into your project.
2. Bind tokens verbatim; build components from `ui_kits/app/components/`.
3. Follow `DESIGN.md` rules; keep the accent budget to ~2 blue moments per screen.
4. Use `color-mix(in oklab, …)` for tints — never new hex.
5. Reference the applied surfaces in `ui_kits/app/index.html`.

## Contributing

`DESIGN.md` is the source of truth. When you change tokens, update
`colors_and_type.css` and `tokens.css` together, then add a provenance note.
