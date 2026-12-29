# Design System — Mo-ERP (Cypress & Alabaster)

## Visual World

Mo-ERP uses an **editorial ledger & cypress-rail desktop identity** carried directly from `d:\Dev\Projects\Mo-ERP\src\index.css`: high-legibility cool alabaster canvases (`#F4F6F5`, `#F7FAF9`, `#FFFFFF`) anchored by a deep architectural **Cypress** architectural rail (`linear-gradient(162deg, #0D322D 0%, #092521 55%, #071C19 100%)`), authoritative **Brand Teal** actions (`#0F766E` / `#0B5F58`), crisp hairline rules (`#DDE5E3`), and structured tabular-numeric ledger typography.

## Color Tokens

| Role | Token | Hex | Usage |
| --- | --- | --- | --- |
| Primary Brand | `--brand` | `#0F766E` | Primary CTA buttons, active states, focus rings |
| Brand Strong | `--brand-strong` | `#0B5F58` | Primary hover, active text emphasis |
| Brand Soft | `--brand-soft` | `#E7F4F1` | Soft selection tint, active pills, badges |
| Brand Ink | `--brand-ink` | `#11534C` | High-contrast label text on `--brand-soft` |
| Cypress Deep Rail | `--cypress-1 / 2 / 3` | `#0D322D` / `#092521` / `#071C19` | Architectural dark regions, proof bands, spec panel |
| Cypress Mint Accent | `--cypress-accent` | `#2DD4BF` / `#53CBB5` | Checkmarks, telemetry accents on dark cypress only |
| Dark Surface Text | `--on-cypress` / `--on-cypress-muted` | `#F5FAF9` / `#B5DBD3` | ≥ 7:1 contrast copy on Cypress surfaces |
| Canvas | `--canvas` | `#F4F6F5` | Primary page background |
| Surface Subtle | `--surface-subtle` | `#F7FAF9` | Recessed plates, interactive tabs, table headers |
| Surface Pure | `--surface` | `#FFFFFF` | Elevated editorial containers and window frames |
| Primary Ink | `--ink` | `#14231F` | Headings and primary copy |
| Secondary Ink | `--ink-2` | `#354541` | Body prose |
| Muted Ink | `--muted` | `#4E5E5A` | Captions and metadata (≥ 4.5:1 on white/canvas) |
| Hairline Line | `--line` / `--line-soft` | `#DDE5E3` / `#EAF0EE` | Structural dividers and container borders |
| Semantic Warn | `--warn` / `--warn-soft` | `#9A5208` / `#FFF3DD` | Sandbox/offline status callouts |

## Typography

- **Primary Family:** `Tajawal` (self-hosted `.woff2`, weights `400`, `500`, `700`, `800`) for both Arabic RTL and English LTR so the brand voice remains unified across language toggle.
- **Technical/Data Monospace:** `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` with `font-variant-numeric: tabular-nums` strictly for codes, schema tables, keyboard shortcuts, and sandbox password `1234`.
- **RTL Discipline:** `letter-spacing: 0` on all Arabic text; `line-height >= 1.6` for Arabic prose; `text-wrap: balance` on headings; logical CSS properties exclusively (`margin-inline`, `padding-inline`, `inset-inline`, `border-inline`).

## Component & Motion Grammar

- **Elevation:** Subtle offset hairline shadows (`0 1px 2px rgba(15,35,31,0.04), 0 16px 38px rgba(15,35,31,0.06)`), zero glowing neon halos, zero one-sided accent bars.
- **Interactive Controls:** 10–14px border radius, crisp `1px solid var(--line)` borders, 44px minimum touch height on mobile, `:focus-visible` `2px solid var(--brand)` with `2px` offset.
- **Motion:** Single exponential ease-out curve `cubic-bezier(0.22, 1, 0.36, 1)` opted in via `@media (prefers-reduced-motion: no-preference)`.
- **Top-Layer Lightbox:** Native `<dialog closedby="any">` with `overscroll-behavior: contain` and click-outside pointer fallback.
