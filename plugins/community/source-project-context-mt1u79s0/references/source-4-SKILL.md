---
name: spiffmeter-design-system
description: Apple-style, data-first design system for SPIFFMeter competency tools — precision editorial, restrained blue accent, white-space discipline.
user-invocable: true
---

# SPIFFMeter Design System

A reusable Open Design package for building interfaces in the SPIFFMeter design language —
dense, data-first competency tools on Apple's precision editorial aesthetic, with one action
blue and white-space discipline.

**What's inside:**

- `colors_and_type.css` — reusable color + typography tokens (source-locked).
- `tokens.css` — spacing, radius, elevation, motion, layout tokens.
- `DESIGN.md` — canonical rules (context, color, type, spacing, components, motion, voice, anti-patterns).
- `assets/` + `build/` — preserved brand mark, app icon, avatar palette, runtime icon set.
- `preview/` — focused review cards for reviewers and agents.
- `ui_kits/app/` — applied interface kit with an index and component files.

**Source context:**

Based on the SPIFFMeter prototype (`spiffmeter-skill-matrix.html`), an internal
competency tool (assessment cycles, skill-to-role mapping, 5-level proficiency,
RBAC) built on the Apple design system. Evidence and provenance live in
`context/provenance.md`; the original file is kept at the workspace root.

**When to use this skill:**

Use for prototypes, mockups, interfaces, and artifacts in this design language:
competency matrices, skill dashboards, team rosters, assessment flows, and admin /
access-control screens — anything that should read as precision editorial with restrained
blue accent and white-space discipline.

**How to use:**

1. Copy `colors_and_type.css` and `tokens.css` (or `ui_kits/app/app.css`) into your build.
2. Bind tokens verbatim via `var(--*)`; compose screens from `ui_kits/app/components/`.
3. Check `README.md` and `preview/` for the review workflow and references.
4. Follow `DESIGN.md` for layout, motion, and interaction-state rules.

**Design-system highlights:**

- One action blue (`--accent`) used sparingly; neutral ramp from `#1d1d1f` to `#86868b`.
- Apple SF Pro display/body stacks with Helvetica fallback; 8px spacing grid and tiered radius.
- Heatmap proficiency cells, role-badge RBAC, pill tabs and chips, blue global focus ring.
- Hover brightens backgrounds, never dims foreground; disabled is the only reduced-contrast state.

## Anti-patterns to avoid

- Raw hex outside the token files; competing accent families; heavy shadows or loose
  display tracking; text that gray-outs on hover; emoji as functional icons.

## Tokens are the contract

The `:root` blocks in `colors_and_type.css` and `tokens.css` are the source of
truth. Derive every tint with `color-mix(in oklab, …)` and reference every
color via `var(--*)`.
