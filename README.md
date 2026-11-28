# Nexora Engine

> Business documents, estimating tools and calculators for contractors — one Windows app that works online or offline.

![Nexora Engine Home](screenshots/home-dark-1920.png)

**[Download for Windows](https://www.nexoraengine.xyz)**

**v0.1.12** · Windows 10 / 11 (64-bit) · 78.53 MB installer (82,346,401 bytes) · every build is also on [GitHub Releases](https://github.com/RealRren/nexora-engine-releases/releases)

`SHA-256 3d83a136b497a008416e3600186aea435046f3fb6fe79fef1206b995829b4d5e`

> This is a **showcase** repository. The source code is private. This page shows what the app does and how it was built.

---

## What it does

**Business documents (ERP)**
- Quotation, Pro Forma Invoice, Tax / Commercial Invoice, Delivery Note
- Totals, discount, VAT and freight calculated automatically
- Print to PDF exactly as shown on screen
- Export to Excel (.xlsx), verified in real Microsoft Excel

**Canva-style document editor**
- Move, resize, layer and overlap any element
- Insert text boxes, tables, images, shapes and extra pages
- Text tools: fonts, colours, lists, spacing, borders
- Copy / paste, multi-select, right-click menu, undo / redo
- Figures always stay tied to the form, so edits can't break the totals

**Letterhead and company seal**
- Your company details on every sheet and every printed page
- Upload a seal image once — it prints with the signature block

**Templates (Premium)**
- Save a finished layout as a template and start the next document from it
- Templates sync with the account, so a layout made on one PC is on the next

**Estimating tools and calculators**
- BOQ, Qty & Rate, Variation Order, Import Tax, Scope Guard report
- Calculator reports ready to print

**Library and cloud**
- Every document is saved, reloadable and re-downloadable from any device
- Synced to your account, and still usable offline
- A free account gets one free run of every tool; Premium lifts the limits on all of them at once ($12.99 / month or $124.99 / year, requested in the app)

**Account**
- Sign up with an emailed code, password reset by code
- Free and Premium plans
- Support tickets inside the app

**App**
- Windows desktop app, works offline, syncs when online
- Checks for a new release on every start and installs it
- Dark and light themes
- Sinhala and Tamil text supported
- Spell check in every text field

---

## Screenshots

| | |
|---|---|
| ![Home, dark](screenshots/home-dark-1920.png) | ![Home, light](screenshots/home-light-1280.png) |
| Home dashboard, dark | Home dashboard, light |
| ![Editor](screenshots/editor.png) | ![Editor, dark](screenshots/editor-dark.png) |
| Document editor, light | Document editor, dark |
| ![Library](screenshots/library.png) | ![Library, dark](screenshots/library-dark.png) |
| Saved documents library, light | Saved documents library, dark |
| ![Quotation](screenshots/quotation.png) | ![Pro Forma Invoice](screenshots/proforma-invoice.png) |
| Quotation, ready to print | Pro Forma Invoice, ready to print |
| ![Tax Invoice](screenshots/tax-invoice.png) | ![Delivery Note](screenshots/delivery-note.png) |
| Tax Invoice, ready to print | Delivery Note, ready to print |

### Editor in action

![Editor demo](screenshots/editor-demo.gif)

*All screenshots use demo data.*

---

## Built with

| Area | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript |
| Desktop | Electron shell, Windows installer, automatic updates |
| Auth and database | Supabase (Postgres, Row Level Security) |
| Exports | Print-to-PDF, Excel (.xlsx) |
| Releases | GitHub Releases + electron-updater |

## How it was built

- Built with AI-assisted development: I planned each task, wrote the specs and acceptance checks, and reviewed every result before it was accepted.
- Every change runs through automated test sweeps (calculations, contrast/accessibility, login protection, Excel output, editor behaviour) before it is committed.
- Database access is locked down with Row Level Security: each user can only read and write their own rows.

---

## Status

Current release: **v0.1.12** (22 October 2026) · [All versions](https://github.com/RealRren/nexora-engine-releases/releases)

## Contact

Made by **[RealRren](https://github.com/RealRren)**. For questions, open an issue in this repository.
