# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

delegated: Static self-hosted HTML/CSS/JS on GitHub Pages (`/docs`) with zero runtime dependencies and self-hosted Tajawal fonts, paired with the compiled interactive browser demo at `/docs/demo/`.

## Users

1. **Commercial buyers & store owners** (supermarkets, multi-branch retail stores, distributors, and accountants in Egypt, Saudi Arabia, and MENA) evaluating Mo-ERP to run daily POS, multi-warehouse inventory, treasury, installments, and ZATCA Phase-1 invoicing without stopping when internet drops.
2. **Technical evaluators & portfolio reviewers** (hiring managers, CTOs, and freelance clients) inspecting engineering rigor: offline-first AES-256-GCM outbox + MySQL ACID sync, 20-table relational MySQL architecture, hardened Electron security, 77/77 automated tests, and the companion Rust + Tauri v2 Ed25519 License Studio.

## Product Purpose

Public portfolio showcase and interactive live sandbox gateway for **Mo-ERP** (hosted on GitHub Pages at `https://mohamedredaaa.github.io/mo-erp-showcase/`). Success means a visitor understands Mo-ERP's offline-first multi-branch strength within seconds, explores real production screens and architecture, and launches the live interactive browser demo (`./demo/`, password `1234`) immediately—while keeping the production source code and Windows installers private in the core repository.

## Positioning

Unlike web-only cloud ERPs that freeze checkout lanes when internet drops—or legacy Windows ERPs stuck on a single unencrypted machine—Mo-ERP delivers continuous offline-first POS with AES-256-GCM FIFO auto-sync, MySQL ACID multi-cashier concurrency, independent per-branch inventory and P&L analytics, a 20-table relational MySQL architecture, 3-role silent Windows printing, and offline Ed25519 hardware licensing backed by a native Rust + Tauri v2 License Studio.

## Operating Context

- Viewed on desktop and mobile browsers in **Arabic (RTL, default)** and **English (LTR, instant live toggle)** with full bidirectional fidelity (`dir`, `lang`, `<bdi>` isolation).
- Primary conversion action: launch the live interactive web sandbox (`./demo/`, password `1234`) and inspect real screens, architecture, and verification facts.
- Zero proprietary source code, zero `.exe` installers, and zero unverified commercial claims (no fabricated testimonials, prices, or customer logos).

## Capabilities and Constraints

- Confirmed verified facts only:
  - Offline-first POS queueing (`AES-256-GCM` FIFO outbox) with idempotent `sync_tx_log` (`UNIQUE client_tx_id`) and poison-pill quarantine.
  - Multi-branch independent inventory, atomic transfers, per-branch P&L/margin/COGS/cashier comparison, and Main-Process branch RBAC.
  - 20-table relational MySQL architecture (16 core ERP/accounting tables + 4 security/sync tables: `audit_logs`, `login_attempts`, `security_alerts`, `sync_tx_log`).
  - ZATCA Phase-1 TLV Base64 QR (Tags 1–5) + Arabic Tafqeet + Code-128B/EAN-13 Barcode Studio + weighing-scale barcode parsing.
  - Smart silent Windows printing across 3 independent roles (`A4`, `80mm Thermal`, `Barcode`) with `Win32_Printer` offline detection.
  - Hardened Electron sandbox (`sandbox: true`, `contextIsolation: true`, zero secrets in renderer), Windows DPAPI + AES-256-GCM vault, `scrypt` + `timingSafeEqual` 5-attempt/15-min lockout, 14-copy rolling SHA-256 backups, and Ed25519 offline licenses paired with native Rust + Tauri v2 License Studio.
  - 77/77 automated tests passing (live MySQL concurrency, offline sync survival, Rust cryptographic parity, backup tamper rejection, UI a11y audit with 0 findings).
- Explicit constraint: Do NOT distribute Windows `.exe` binaries or source files in the public repo.

## Brand Commitments

- **Product Name:** `Mo-ERP`
- **Brand Mark:** Folded Ledger `M` geometric squircle (`docs/favicon.svg`) in deep Cypress `#0D3832`/`#08201D` with faceted mint/teal folds (`#53CBB5`, `#3BA492`, `#B5EBE0`, `#F5FAF9`).
- **Incumbent Brand Identity (from Mo-ERP Desktop App `src/index.css`):** Cypress & Alabaster editorial system — deep Cypress dark rail (`#0D322D` → `#071C19`), crisp brand teal (`#0F766E`, strong `#0B5F58`, soft `#E7F4F1`, ink `#11534C`), clean alabaster/cool-canvas grounds (`#F4F6F5`, `#F7FAF9`, `#FFFFFF`), ink `#14231F` / `#354541` / `#4E5E5A`, hairline borders `#DDE5E3` / `#EAF0EE`, semantic warn `#9A5208` / `#FFF3DD`, and Tajawal (`400`, `500`, `700`, `800`) typography.
- **Voice:** Direct, precise, verifiable operational & engineering clarity—zero hype, zero fabricated testimonials.

## Evidence on Hand

- `docs/favicon.svg` — Official Folded Ledger `M` brand mark.
- `docs/screenshots/01-dashboard.png` — Executive Multi-Branch Dashboard.
- `docs/screenshots/02-pos-invoice.png` — Smart POS & Invoice Editor.
- `docs/screenshots/03-zatca-invoice-print.png` — ZATCA Phase-1 Simplified Tax Invoice & QR.
- `docs/screenshots/04-branch-reports.png` — Multi-Branch Analytics & 12 Financial Reports.
- `docs/screenshots/05-inventory-items.png` — Multi-Warehouse Inventory & Pricing.
- `docs/screenshots/06-treasury-cheques.png` — Treasury, Banks, Gateways & Cheques.
- `docs/screenshots/07-settings-mysql.png` — Company Identity, ZATCA VAT & MySQL Profiles.
- `docs/screenshots/08-login-multicompany.png` — Multi-Company Cypress-Rail Login Screen.
- `docs/demo/index.html` — Compiled live interactive browser sandbox (password `1234`).
- `docs/fonts/tajawal-*.woff2` — Self-hosted Arabic & Latin Tajawal font subsets.
- Absent (do not fabricate): customer testimonials, pricing tiers, download counts, third-party client logos.

## Product Principles

1. **Prove with the real system:** Lead with actual live product screens, real mechanisms, and one-click access to the working browser sandbox.
2. **Serve both audiences simultaneously:** Let store owners grasp daily operational value immediately while giving technical evaluators verifiable architectural depth on demand.
3. **Strict Brand Fidelity:** Carry Mo-ERP's exact Cypress-and-Alabaster token grammar, Folded Ledger `M` mark, and Tajawal typography seamlessly from the showcase page into the live demo.
4. **Native Bilingual Parity:** Treat Arabic RTL and English LTR as equal first-class layouts using logical CSS properties, `<bdi>` isolation, and zero letter-spacing on Arabic.

## Accessibility & Inclusion

- WCAG AA contrast (≥ 4.5:1 body, ≥ 3:1 large text & UI borders), full keyboard operability, native `<dialog>` top-layer lightbox, visible `:focus-visible` rings, skip link, semantic landmarks, and `prefers-reduced-motion` respect.
