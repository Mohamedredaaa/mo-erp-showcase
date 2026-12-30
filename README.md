<div align="center">
  <img src="docs/favicon.svg" alt="Mo-ERP Logo" width="88" height="88" />
  <h1>Mo-ERP</h1>
  <p>
    <strong>Offline-First Multi-Branch Windows Desktop ERP, POS &amp; Accounting Suite</strong><br/>
    <sub>نظام محاسبة ومخزون ونقاط بيع متكامل لسطح المكتب — متعدد الفروع والشركات، يعمل أوفلاين ويزامن تلقائياً</sub>
  </p>

  <p>
    <a href="https://mohamedredaaa.github.io/mo-erp-showcase/demo/">
      <img src="https://img.shields.io/badge/%E2%96%B6%20Live%20Interactive%20Demo-Try%20Now-0F766E?style=for-the-badge" alt="Try Live Interactive Demo" />
    </a>
    <a href="https://mohamedredaaa.github.io/mo-erp-showcase/">
      <img src="https://img.shields.io/badge/Showcase%20Website-Explore%20Features-0D322D?style=for-the-badge" alt="Showcase Website" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%20x64-0F766E?style=flat-square&logo=windows" alt="Windows x64" />
    <img src="https://img.shields.io/badge/Electron-45-0D322D?style=flat-square&logo=electron&logoColor=white" alt="Electron 45" />
    <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.7%20Strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.7 Strict" />
    <img src="https://img.shields.io/badge/MySQL-5.7%20%2F%208.0%20ACID-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL ACID" />
    <img src="https://img.shields.io/badge/License%20Studio-Rust%20%2B%20Tauri%20v2-DEA584?style=flat-square&logo=rust&logoColor=black" alt="Rust + Tauri v2" />
    <img src="https://img.shields.io/badge/Tests-80%20Passing-16A34A?style=flat-square" alt="77 Tests Passing" />
    <img src="https://img.shields.io/badge/Status-Proprietary%20Showcase-475569?style=flat-square" alt="Proprietary Showcase" />
  </p>

  <p>
    <a href="#live-interactive-demo">Live Demo</a> •
    <a href="#visual-showcase">Screenshots</a> •
    <a href="#core-strengths">Key Strengths</a> •
    <a href="#system-architecture">Architecture</a> •
    <a href="#security--licensing">Security</a> •
    <a href="#arabic-summary">النسخة العربية</a>
  </p>
</div>

<br/>

<p align="center">
  <a href="https://mohamedredaaa.github.io/mo-erp-showcase/demo/">
    <img src="docs/screenshots/01-dashboard.png" alt="Mo-ERP Executive Multi-Branch Dashboard" width="100%" />
  </a>
  <br/>
  <em>Executive Multi-Branch Dashboard — real-time KPIs, independent branch comparison, 7-day sales performance, and native Arabic RTL typography.</em>
</p>

> **Portfolio Showcase Repository:** This public repository hosts the **product showcase, screenshots, architecture overview, and browser-based interactive sandbox demo** of Mo-ERP. Production source code and Windows installers are kept private in the core product repository until the official demo release.

---

## Live Interactive Demo

Try Mo-ERP directly in your browser — no installation required:

- **Launch Interactive App:** **[https://mohamedredaaa.github.io/mo-erp-showcase/demo/](https://mohamedredaaa.github.io/mo-erp-showcase/demo/)**
- **Product Showcase Page:** **[https://mohamedredaaa.github.io/mo-erp-showcase/](https://mohamedredaaa.github.io/mo-erp-showcase/)**
- **Sandbox Login Password:** `1234` (supports switching between Admin, Accountant, and Cashier roles)

> The live web sandbox runs locally inside your browser (`localStorage`) with rich sample inventory, invoices, cheques, installments, and multi-branch reports — desktop-exclusive modules (Windows DPAPI vault, LAN/TLS MySQL sync, Ed25519 hardware licensing, and silent thermal printing) are part of the Windows desktop build.

---

## Overview

**Mo-ERP** is a production-hardened Windows desktop ERP & Point-of-Sale suite engineered for supermarkets, retail chains, and multi-branch commercial businesses. Built with an editorial Arabic RTL interface (**Cypress & Alabaster** design language, WCAG AA contrast), it combines **offline-first cashier continuity**, **independent per-branch inventory and P&L analytics**, **a 20-table relational MySQL ACID architecture (Local / LAN / Cloud TLS)**, **ZATCA Phase-1 QR invoicing**, **smart silent printing**, and **hardware-bound Ed25519 offline licensing** backed by a companion **Rust + Tauri v2 License Studio**.

---

## Visual Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/02-pos-invoice.png" alt="Smart POS and Invoice Editor" width="100%" />
      <p align="center"><strong>Smart POS &amp; Invoice Editor</strong><br/><sub>Barcode &amp; weighing-scale scanning, multi-unit pricing, serial/expiry tracking, split payments, cash change calculator, and keyboard shortcuts (<code>F2</code>, <code>F9</code>, <code>Ctrl+S</code>).</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/03-zatca-invoice-print.png" alt="ZATCA Phase-1 Tax Invoice Print Preview and QR" width="100%" />
      <p align="center"><strong>ZATCA Phase-1 Tax Invoice &amp; QR Engine</strong><br/><sub>Byte-for-byte TLV Base64 QR (Tags 1–5), Arabic amount-in-words (Tafqeet), A4 &amp; 80mm thermal receipt layouts, and interactive QR payload inspector.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/04-branch-reports.png" alt="Multi-Branch Analytics and Financial Reports" width="100%" />
      <p align="center"><strong>Multi-Branch Analytics &amp; 12 Financial Reports</strong><br/><sub>Side-by-side branch comparison (net sales, COGS, net profit, margins, stock value, top items, cashier totals) plus P&amp;L, VAT, stock valuation, and Excel/CSV export.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/05-inventory-items.png" alt="Multi-Warehouse Inventory Management" width="100%" />
      <p align="center"><strong>Multi-Warehouse Inventory &amp; Barcode Studio</strong><br/><sub>Independent stock balances per branch, weighted average cost replay, 4 price tiers, secondary units, reorder alerts, and Code-128B / EAN-13 sticker studio.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/06-treasury-cheques.png" alt="Treasury, Banks and Commercial Cheques" width="100%" />
      <p align="center"><strong>Treasury, Banks &amp; Payment Gateways</strong><br/><sub>Cashboxes &amp; bank accounts with automatic Mada/Visa gateway fee calculation, receipts, payments, transfers, commercial cheques, and fast multi-row daily entries.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/07-settings-mysql.png" alt="Company Identity, ZATCA VAT and Multi-Company MySQL" width="100%" />
      <p align="center"><strong>Multi-Company Profiles &amp; Cloud/LAN MySQL</strong><br/><sub>Isolated encrypted local vaults or TLS-secured MySQL servers, 1-click Local → MySQL promotion, existing MySQL import, and 14-copy rolling encrypted backups.</sub></p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/08-login-multicompany.png" alt="Multi-Company Secure Login Screen" width="88%" />
  <br/>
  <em>Multi-Company Login — instant switching between isolated company profiles with Workstation Master PIN protection and role-based access control.</em>
</p>

---

## Core Strengths

| Pillar | Engineering Highlights |
| --- | --- |
| **Offline-First POS & Auto-Sync** | When LAN or cloud connectivity drops, cashiers keep selling and printing without interruption. Sales, returns, and receipts queue in an **AES-256-GCM** encrypted FIFO outbox, replay idempotently via `sync_tx_log` (`UNIQUE client_tx_id`), quarantine poison-pill errors, and surface stock conflicts transparently. |
| **Multi-Branch Concurrency & Analytics** | Supports simultaneous multi-cashier terminals per branch alongside independent per-branch inventory. Enforces **MySQL ACID transactions** (`SELECT ... FOR UPDATE`), atomic inter-branch transfers, 30-second encrypted LAN device pairing (`MOERP-CONN1` + 6-digit PIN), and Main-Process branch RBAC. |
| **20-Table ACID MySQL Engine** | Complete 16-table core ERP/accounting relational schema plus 4 dedicated security & sync tables (`audit_logs`, `login_attempts`, `security_alerts`, `sync_tx_log`) — start locally with zero server and promote to LAN or TLS 1.2+ Cloud MySQL with one click. |
| **ZATCA Phase-1 QR & Hardware Barcode** | Exact TLV Tags 1–5 Base64 QR encoder with built-in byte-for-byte comparator and decoder, ISO/IEC 15417 **Code-128B** & **EAN-13** crisp SVG Barcode Studio (21 sticker parameters), and weighing-scale barcode parsing (`21xxxxxwwwwwc`). |
| **Smart Silent Printing (3 Roles)** | Dedicated silent printing bindings for **A4 Invoices/Reports**, **80mm Thermal Receipts**, and **Thermal Barcode Labels**. Auto-binds on first print and detects offline/unplugged Windows printers (`Win32_Printer`) with instant fallback selection. |
| **Fortress Security & Offline Licensing** | Hardened Electron sandbox (`sandbox: true`, `contextIsolation: true`, strict CSP, zero secrets in renderer), **Windows DPAPI** + `AES-256-GCM` credential vault, `scrypt` + `timingSafeEqual` auth with 5-attempt/15-min lockout, 14-copy rolling SHA-256 backups, and hardware-bound **Ed25519** offline licenses. |
| **Companion Rust + Tauri v2 License Studio** | Ships a dedicated vendor tool built in native **Rust + Tauri v2** (with automated cryptographic parity tests against the main app) to mint, renew, inspect, and track customer licenses completely offline. |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Renderer["Renderer Process (Sandboxed React 19 + Tailwind v4)"]
        UI["8 ERP Modules + POS + Reports + Barcode Studio"]
        Store["Dual-Mode Store & Branch Analytics Engine"]
        UI --> Store
    end

    Preload["Typed Preload Bridge (Zero Raw IPC)"]
    Store --> Preload

    subgraph Main["Hardened Electron Main Process"]
        IPC["Origin-Checked IPC + Payload Validators"]
        Ctrl["Session Controller & scrypt Auth"]
        Mut["Accounting Mutator + Branch RBAC"]
        Sync["Resilient MySQL Repo + Encrypted FIFO Outbox"]
        Print["Smart Silent Printer Engine (A4 / 80mm / Barcode)"]
        Sec["Windows DPAPI + AES-256-GCM Vault & Ed25519 Engine"]
        Backup["14-Copy Rolling SHA-256 Encrypted Backups"]
        IPC --> Ctrl --> Mut
        Ctrl --> Sync
        Ctrl --> Print
        Ctrl --> Sec
        Ctrl --> Backup
    end

    Preload --> IPC

    subgraph Storage["Isolated Storage Backends"]
        Local["Encrypted Local Vault (.enc)"]
        MySQL["LAN / Cloud TLS MySQL (16 Core ERP + 4 Security/Sync Tables)"]
    end

    Sync --> Local
    Sync --> MySQL

    Studio["Companion License Studio (Rust + Tauri v2)"] -. "Offline Ed25519 Keys" .-> Sec
```

---

## Security & Licensing

- **Zero Secrets in Renderer:** MySQL credentials, TLS PEM certificates, and password hashes remain strictly inside the Main Process.
- **OS-Level Credential Vault:** Master keys are wrapped by **Windows DPAPI**, protecting `AES-256-GCM` vaults and offline POS queues at rest.
- **Brute-Force Defense & Audit Trail:** `crypto.scrypt` + `crypto.timingSafeEqual`, 5-attempt / 15-minute lockout, 100% parameterized SQL, and secret-redacting structured logs.
- **Offline Ed25519 Licensing:** Hardware-bound keys verified 100% offline with monotonic clock-tamper detection and read-only grace mode on expiry.
- **14-Copy Rolling Encrypted Backups:** Automatic SHA-256 verified encrypted backups on close, on schedule, and before migrations or restores.

---

## Engineering Verification

- **Strict TypeScript:** Zero `any`, zero compiler errors across Renderer, Electron Main, and License Studio.
- **80 / 80 Automated Tests Passing:** Live MySQL concurrency & ACID serialization, offline POS outbox survival & auto-sync, branch RBAC isolation, full relational round-trip mapping, Rust/Tauri cryptographic parity, backup tamper rejection, and silent printer decision tests.
- **UI & Accessibility Audit:** **0 findings** across all 10 live screens (WCAG AA contrast, native `<dialog>`, full RTL keyboard navigation, zero horizontal overflow).

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Desktop Shell** | Electron 45 (Hardened Sandbox), Windows DPAPI, NSIS Windows Installer |
| **Frontend UI** | React 19, TypeScript 5.7 (Strict), Tailwind CSS v4, Vite 8, Tajawal Typography |
| **Database & Sync** | `mysql2/promise` (MySQL 5.7 / 8.0 + TLS 1.2+), ACID Transactions, AES-256-GCM Local Vault & FIFO Outbox |
| **Compliance & Hardware** | ZATCA Phase-1 TLV Base64 QR, Code-128B / EAN-13 SVG, Weighing Scale Parser, Windows Spooler / WMI |
| **Vendor License Studio** | Native **Rust + Tauri v2** (Ed25519 signing, DPAPI vault, customer ledger) |

---

<div dir="rtl" id="arabic-summary">

## النسخة العربية — ملخص النظام ونقاط القوة

**Mo-ERP** هو نظام سطح مكتب احترافي لإدارة المحاسبة والمخزون ونقاط البيع (**Windows**) مصمم للسوبرماركت والمتاجر والشركات متعددة الفروع، بواجهة عربية أصلية سريعة (**RTL**) وتجربة استخدام عملية:

- **جرّب النظام مباشرة من المتصفح الآن:** **[تشغيل الديمو التفاعلي الأونلاين](https://mohamedredaaa.github.io/mo-erp-showcase/demo/)** *(كلمة المرور التجريبية: `1234`)*
- **صفحة العرض الكاملة:** **[زيارة موقع عرض Mo-ERP](https://mohamedredaaa.github.io/mo-erp-showcase/)**

### أبرز نقاط القوة
- **عمل الكاشير أوفلاين بدون توقف مع المزامنة التلقائية:** عند انقطاع الإنترنت أو الشبكة، يواصل الكاشير البيع والطباعة بشكل طبيعي مع حفظ العمليات في طابور مشفّر (`AES-256-GCM`) ورفعها تلقائياً بالترتيب دون تكرار فور عودة الاتصال.
- **إدارة متعددة الفروع بمخزون مستقل وتحليلات فورية:** مقارنة شاملة بين الفروع (صافي المبيعات، التكلفة، صافي الربح، الهامش، متوسط الفاتورة، أداء الكاشير، والنواقص) مع تحويلات مخزنية ذرية وصلاحيات دقيقة لكل مستخدم ومخزن وخزينة.
- **قاعدة بيانات MySQL علاقاتية مرنة (20 جدول ACID):** إمكانية البدء فوراً على خزنة محلية مشفرة بدون خادم، أو الترقية بضغطة زر إلى خادم MySQL محلي/شبكي (وربط الأجهزة خلال 30 ثانية عبر رمز مشفّر) أو سحابي مشفّر بـ `TLS 1.2+`.
- **فاتورة إلكترونية (ZATCA Phase-1) واستوديو باركود وميزان إلكتروني:** توليد رمز QR مطابق بايت-ببايت، وطباعة ملصقات باركود `Code-128B / EAN-13`، وقراءة باركود الميزان الإلكتروني تلقائياً.
- **الطباعة الصامتة الذكية لـ 3 طابعات مستقلة:** ربط تلقائي لطابعة `A4` وطابعة الكاشير الحرارية `80mm` وطابعة الباركود، مع اكتشاف فوري لانفصال أي طابعة في ويندوز.
- **تأمين متكامل ونظام تراخيص أوفلاين (Ed25519 + Rust/Tauri):** تشفير كامل بـ `Windows DPAPI + AES-256-GCM`، مصادقة `scrypt` مع قفل ضد محاولات الاختراق، 14 نسخة احتياطية مشفرة دورياً، وتطبيق مستقل للمالك مبني بـ **Rust + Tauri v2** لإصدار وتجديد التراخيص أوفلاين.

</div>

---

## Contact

- **WhatsApp:** [Chat on WhatsApp](https://wa.me/966541688578)
- **Email:** [moamer.work@gmail.com](mailto:moamer.work@gmail.com)
- **LinkedIn:** [Mohamed Amer](https://www.linkedin.com/in/mohamed-amer-2b5754190/)
- **GitHub:** [@Mohamedredaaa](https://github.com/Mohamedredaaa)

<p align="center">
  <sub>© 2026 Mohamed Reda Amer — Mo-ERP Portfolio Showcase. All rights reserved.</sub>
</p>

