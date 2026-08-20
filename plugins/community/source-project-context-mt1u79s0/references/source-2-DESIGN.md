# SpiffMeter — Team Skill Matrix Design System

> Design system: **Apple** (precision editorial language; restrained blue accent; white-space discipline)
> Source artifact: `spiffmeter-skill-matrix.html` — a single-file, interactive internal tool (web prototype).
> Kit: `colors_and_type.css` + `tokens.css` — the reusable binding contract.

## Product context

SpiffMeter is an internal competency-management product. It lets an org run assessment
cycles, map skills to job roles, rate people against a 5-level proficiency scale, and
track coverage, gaps and access (RBAC). It is a **dense, data-first tool**: the
Apple-derived chrome stays thin so the matrix and the numbers carry the visual weight. It is
not a showcase site — it is a working instrument for managers and team leads to plan growth
("so growth is a plan, not a guess").

Primary screens: sign in, skill matrix, team roster, skills library, insights,
assessment cycles, and an access-control (RBAC) matrix. All are tabbed views inside a
single app shell.

## Source of truth

The `:root` token block in `spiffmeter-skill-matrix.html` is the binding
contract. `colors_and_type.css` and `tokens.css` mirror it verbatim. Do not
introduce raw hex values outside those files; reference every color via `var(--*)`. Do not
reintroduce a corporate-default palette — this Apple system governs the artifact.

## Visual theme

- Light, utility-first chrome on `#ffffff` cards and `#f5f5f7` canvases.
- One action blue (`#0071e3`) reserved for primary actions, links, focus, active
  nav, and RBAC "allowed" states.
- Neutral ramp from Near-Black Ink (`#1d1d1f`) text down to `#86868b` meta.
- Keep accent usage to ~2 blue moments per screen: the primary CTA plus one focal
  element.
- Proficiency cells use the green **success** family; `--warn` signals "needs
  attention" gaps. Blue ≈ proficiency while green ≈ expertise/ready is a deliberate
  classification split (see Components).

## Color & palette

| Token | Usage |
|---|---|
| `--accent` | Primary buttons, links, active nav, focus rings, selected filter, RBAC "Allowed", active progress bar |
| `--accent-hover` / `--accent-active` | Button hover (brighten) and active (darken) states |
| `--success` | Proficiency cells L4–L5, positive KPIs, full progress, admin badge dot |
| `--warn` | "Needs attention" / critical gaps, L1 awareness legend, lead badge |
| `--danger` | Login error text |
| `--fg` | Primary text, dark button fill, brand-mark avatar |
| `--fg-2` / `--muted` / `--meta` | Secondary text, body meta, micro meta |
| `--bg` / `--surface` / `--surface-warm` | Cards / page canvas & tab track / header wash & hover tint |
| `--border` / `--border-soft` | Card edges, dividers, table hairlines |

Derived tints come only from `color-mix(in oklab, …)` (see `--accent-wash`,
`--success-l2`, etc.) — never from new hex values. Black `#000000` is reserved
for the login brand panel, the single dark showpiece beside the pale sign-in surface.

## Typography

- **Display** (`--font-display`): SF Pro Display for page titles, KPI values, card
  counts, login hero. Tight leading, `letter-spacing: -0.02em`, weights 600–700.
- **Body / UI** (`--font-body`): SF Pro Text for nav, tables, labels, forms,
  modals. Body baseline ~15px (product) and 16px (login copy).
- **Mono** (`--font-mono`): SF Mono for code / identifiers.

Hierarchy ladder: page-title 28px/700 → section card-title 16px/700 → table
cells bold-numerals 12px → micro labels 11–13px uppercase eyebrow → meta 12px.
Display and body are different families; a single family would flatten the data-dense brief.

## Spacing & layout

- App shell: `grid: var(--nav-w) 1fr`, main content capped at `1280px`.
- 8px spacing grid with 4px micro-steps; section rhythm via `--space-6` / `--space-8`.
- Radius tiers by role: 8px controls/fields (`--radius-sm`), 12–18px cards
  (`--radius-md` / `--radius-lg`), pill capsules (`--radius-pill`), 50% avatars.
- KPI row is 4-up, skill cards 3-up. Narrow screens collapse the nav to a
  horizontal scroll bar (`≤920px`), KPIs to 2 columns, skill cards to 1 column.

## Components

- **Sidebar nav** — `--nav-w` 232px, sticky, light bg. Active item: faint
  blue wash + `--accent-active` text. Section labels uppercase 11px meta.
- **KPI cards** — 4-up, display value 30px, trend chips in success/warn.
- **Competency matrix** — scrollable sticky-header table; row-id and role columns are
  sticky. Proficiency cells form a heatmap: `lvl0` gray empty (`—`); `lvl2`/`lvl3`
  green tints; `lvl4` solid `--success`; hover scale 1.08.
- **Legend** — L1 warn → L2/L3 accent tints → L4 accent → L5 success.
- **Tabs / chips** — pill capsules; active chip inverts to `--fg` fill white text;
  active tab is a white card on a gray track.
- **Progress bars** — 8px pill bar, `--success` fill, or `--accent` while in progress.
- **Level selector** — 5 segmented controls; selected gets accent border + glow.
- **Role badges** — Admin dark → Manager blue → Lead amber → Member/Viewer gray.
- **RBAC check** — circular `.on` = accent check vs `.off` = border circle.
- **Modals** — 520–720px cards, `rgba(0,0,0,0.4)` scrim, `--radius-lg`,
  strong drop shadow; footer right-aligned ghost + accent.
- **Login** — dark brand panel (hero + stats) beside a pale sign-in card; SSO option.

## Motion & interaction

- Motion is brief and standard: `--motion-fast` 150ms / `--motion-base` 220ms,
  `--ease-standard` cubic-bezier(0.28, 0, 0.22, 1).
- Buttons: `btn-accent` hover → `--accent-hover` (brighten), active →
  `--accent-active` (darken); ghost hover → faint accent wash; outline hover →
  `--meta` border; dark hover → `#2b2b2e`.
- Row hover → `--surface-warm` wash; nav item hover → `--surface`; cell hover
  scales 1.08.
- `:focus-visible` → global `--focus-ring` (blue halo); inputs focus →
  `--accent` border + `--focus-ring`.
- Disabled is the only reduced-contrast state.
- Hover state foregrounds never dim toward `--muted`; contrast only ever rises.

## Voice

Calm, capable, outcome-focused. Copy states what the tool does and why it matters,
with zero hype. The product frame is "one view of your team's capability." Lead with
the human value, then the mechanism ("Run assessment cycles, map skills to job roles,
and keep every proficiency level clear"). Page subtitles are quiet and specific
("Product Engineering · 12 members · Updated 2 days ago"). Microcopy is reassuring
("Demo: any credentials work"). Trend chips speak plainly: "Needs attention",
"skills assigned", "vs last quarter".

## Anti-patterns

- Don't add raw hex outside `:root` / the token CSS files; always use `var(--*)`.
- Don't introduce a competing accent color family (no second blue, purple, or gradient wash system).
- Don't loosen display tracking or add heavy shadows/glows; keep chrome thin.
- Don't convert showcase vs commerce into separate palettes — both stay on this contract.
- Don't raise contrast on hover by graying text toward the background.
- Don't add emoji as functional icons; use the stroke icon set in `build/`.
- Don't front-load decoration over data — the matrix and numbers lead.
