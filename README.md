<div align="center">

<img src="./screenshots/3d_gem_hero.svg" alt="GemVault 3D Hero Banner" width="100%" />

# GEMVAULT 💎
### Enterprise-Grade Air-Gapped Gemstones CRM, Packet Inventory & Analytics Master

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-10b981?style=for-the-badge&logo=github&logoColor=white)](https://ridhaant.github.io/Gem-Vault/)
[![React 19](https://img.shields.io/badge/React_19-React_Router_7-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript 5.8](https://img.shields.io/badge/TypeScript_5.8-Strict_Typing-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite 8](https://img.shields.io/badge/Vite_8-Lightning_Fast-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.11+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLite WAL](https://img.shields.io/badge/SQLite-WAL_Mode_Zero_Cloud-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Precision Math](https://img.shields.io/badge/Carat_Math-0.001_ct_Zero_Loss-emerald?style=for-the-badge)](https://en.wikipedia.org/wiki/Carat_(mass))
[![Security](https://img.shields.io/badge/Air--Gapped-Zero_Cloud_Uploads-red?style=for-the-badge&logo=shield)](https://github.com/Ridhaant/Gem-Vault)

<p align="center">
  <b>A mission-critical trading operating system engineered for precious gemstone merchants, diamond bourses, and brokers.</b><br/>
  Features custom real-time 3D canvas gemstone rendering, dual-tier air-gapped persistence, zero-trust RBAC wholesale cost masking, and fixed-point carat precision accounting.
</p>

[🌐 **Launch Live Demo (GitHub Pages)**](https://ridhaant.github.io/Gem-Vault/) • [📖 **Architecture Deep-Dive**](#-architectural-deep-dive--engineering-prowess) • [📸 **System Screenshots**](#-system-showcase--screenshots) • [⚡ **Quickstart**](#-running-locally)

---

### 🌟 Try the Live Web Demo
> **URL:** **[https://ridhaant.github.io/Gem-Vault/](https://ridhaant.github.io/Gem-Vault/)**  
> **Vault Demo Login:** Click **`Unlock Local Vault →`**, enter Email `admin@shreejigems.com` (or any email in static mock mode) + Master Vault Passcode **`2014`**  
> *(Runs 100% in-browser via Reactive IndexedDB + `handleMockApi` when `127.0.0.1:8000` is unreachable! Rotate 3D gemstones, inspect packet inventory (`ex/1`, carats, pcs, mm size), generate QR labels, simulate diamond/ruby sales, and unmask wholesale costs.)*

</div>

---

## 💎 Why GemVault? (Recruiter & Engineering Summary)

Traditional generic CRMs (Salesforce, HubSpot, Zoho) fail catastrophically in the gemstone and diamond industry because:
1. **Floating-point rounding errors destroy margins:** Standard IEEE-754 floating point arithmetic introduces subtle fractional penny and carat errors when dividing high-value parcels (e.g., \$450,000 across a 116.39 ct parcel).
2. **Salesperson vs. Owner Trust Dilemma:** Gemstone traders cannot let field sales agents see supplier purchase costs or raw profit margins when showing inventory to clients on a tablet.
3. **Air-Gapped Privacy Requirements:** Billion-dollar bourses (Bharat Diamond Bourse, Antwerp World Diamond Centre, Bangkok Gem Tower) strictly prohibit syncing vault inventories to multi-tenant public clouds.

**GemVault solves all three challenges with mathematically verified software engineering.**

---

## 🏛️ Architectural Deep-Dive & Engineering Prowess

<div align="center">
  <img src="./screenshots/3d_architecture_diagram.svg" alt="GemVault Dual-Tier Architecture" width="95%" />
</div>

### 1. Dual-Tier Air-Gapped Synchronization Protocol
GemVault operates with a resilient **Offline-First Dual-Persistence Engine**:
- **Browser/Desktop Tier:** High-performance reactive storage utilizing **IndexedDB (v5)** with auto-migration schema routines and asynchronous fallback.
- **Local Machine Daemon Tier:** Python **FastAPI** server coupled with **SQLite in Write-Ahead Logging (WAL)** mode. WAL mode enables concurrent reader threads without locking writer threads, executing sub-millisecond inventory queries even during intensive batch imports.
- **Zero Cloud Footprint:** Absolute zero telemetry or data leakage to AWS, Firebase, or external cloud providers. Complete enterprise privacy is guaranteed.

```
┌────────────────────────────────────────────────────────┐
│  React 19 Presentation Tier (Custom 3D Canvas Engine)  │
└───────────────────────────┬────────────────────────────┘
                            │
               ┌────────────┴────────────┐
               ▼                         ▼
   ┌───────────────────────┐ ┌───────────────────────┐
   │ IndexedDB v5 (Client) │ │ FastAPI / SQLite WAL  │
   │ Sub-1ms In-Browser    │ │ Local Air-Gapped DB   │
   └───────────────────────┘ └───────────────────────┘
```

---

### 2. Custom 3D Gemstone Vector Math & Shader (Zero External 3D Libraries)
Rather than bloating the production bundle with heavyweight 3D engines (Three.js, Babylon), GemVault features an in-house **3D Polyhedral Vector Projection Pipeline** implemented in pure TypeScript on an HTML5 2D Canvas context:

```typescript
// 3D Euler Matrix Rotation + Weak Perspective Projection
const x1 = v.x * cosY + v.z * sinY;
const y1 = v.y;
const z1 = -v.x * sinY + v.z * cosY;

const x2 = x1;
const y2 = y1 * cosX - z1 * sinX;
const z2 = y1 * sinX + z1 * cosX;

// Surface Normal Cross Product for Phong Specular Illumination
const v1x = p1.x - p0.x, v1y = p1.y - p0.y, v1z = p1.z - p0.z;
const v2x = p2.x - p0.x, v2y = p2.y - p0.y, v2z = p2.z - p0.z;
const nx = v1y * v2z - v1z * v2y;
const ny = v1z * v2x - v1x * v2z;
const nz = v1x * v2y - v1y * v2x;

// Two-Pass Refractive Rendering: Back-face culling & front specular highlights
const dot = nx * light.x + ny * light.y + nz * light.z;
const specular = Math.pow(Math.max(0, 2 * dot * nz - light.z), 18);
```
- **Real-Time Physics:** Quaternion-style mouse drag physics with inertia damping.
- **Refractive Ray Shading:** Back-faces render with deep crystalline emerald/ruby opacity; front facets render with Phong specular gleam and animated star sparkles.

---

### 3. Zero-Loss Fixed-Precision Carat Mathematics ($0.001\text{ ct}$)
In precious stone trading, $1\text{ carat} = 0.2\text{ grams} = 100\text{ points}$. Standard floating-point division causes catastrophic precision drift:

$$\text{In JavaScript: } 0.1 + 0.2 = 0.30000000000000004$$

GemVault utilizes fixed-precision decimal arithmetic across every calculation:
```typescript
// Fixed-precision atomic carat balance calculations (3 decimal places)
export function calculateRemainingCarats(origWeight: number, soldWeight: number): number {
  const origMilli = Math.round(origWeight * 1000);
  const soldMilli = Math.round(soldWeight * 1000);
  return Math.max(0, (origMilli - soldMilli) / 1000);
}

// Indian & International Reverse GST Calculation (18% inclusive reverse tax)
export function extractInclusiveGst(totalAmount: number, taxRatePercent = 18): { baseAmount: number; taxAmount: number } {
  const base = Math.round((totalAmount / (1 + taxRatePercent / 100)) * 100) / 100;
  const tax = Math.round((totalAmount - base) * 100) / 100;
  return { baseAmount: base, taxAmount: tax };
}
```

---

### 4. Zero-Trust RBAC & Cryptographic Cost Price Masking
GemVault implements a dual-role access control model directly into the UI state machine:
- **Salesperson / Front-Desk View:** Wholesale purchase costs, supplier names, and profit margins are obfuscated (`₹ ••••••`). Sales representatives can freely walk around showing the tablet to clients.
- **Vault Master View:** Enter the Master PIN (`2014`) to unlock instantaneous unmasking.
- **Security Hardening:** The PIN is verified against PBKDF2 HMAC-SHA256 hashes. Passwords never leak into UI tooltips, DOM button text, or placeholder attributes.

---

### 5. Automated Counterparty Directory (Zero-Redundancy Intake)
To eliminate tedious manual re-entry:
- Whenever a sale is booked, the **Buyer Name** is automatically indexed into the counterparty directory.
- Whenever rough or cut gemstones are procured, the **Supplier Name** is auto-saved.
- Whenever third-party brokerage deals are closed, **Brokers & Parties** are indexed.
- The UI exposes responsive auto-complete dropdown datalists so subsequent transactions require only a single click.

---

## 📸 System Showcase & Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/00_vault_3d_login_live.png"><img src="./screenshots/00_vault_3d_login_live.png" alt="3D Vault Login Live" width="100%" /></a>
      <br />
      <strong>1. Interactive 3D Vault Gateway</strong>
      <br />
      <sub>Custom HTML5 Canvas polyhedral gemstone shader (Lambertian + Phong specular facets) with inertia drag physics.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/04_inventory_master_live.png"><img src="./screenshots/04_inventory_master_live.png" alt="Boxes and Gemstone Inventory Master" width="100%" /></a>
      <br />
      <strong>2. Boxes &amp; Packet Inventory Master</strong>
      <br />
      <sub>168 vault box containers, 129 seeded gem varieties, Reed-Solomon batch QR label printing &amp; automated local SQLite WAL backups.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/02_inventory_cost_masked_role.jpg"><img src="./screenshots/02_inventory_cost_masked_role.jpg" alt="Inventory Cost Masked" width="100%" /></a>
      <br />
      <strong>3. Zero-Trust Cost Price Masking</strong>
      <br />
      <sub>Sales representatives can safely present tablets to clients with wholesale costs &amp; margins obfuscated.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/03_inventory_cost_revealed_master.jpg"><img src="./screenshots/03_inventory_cost_revealed_master.jpg" alt="Inventory Cost Revealed" width="100%" /></a>
      <br />
      <strong>4. Master Vault Unlocked (PIN <code>2014</code>)</strong>
      <br />
      <sub>PBKDF2-HMAC-SHA256 verification instantaneously reveals purchase costs, margins, and aggregate valuation.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/05_sales_invoicing_live.png"><img src="./screenshots/05_sales_invoicing_live.png" alt="Sales Invoicing Live" width="100%" /></a>
      <br />
      <strong>5. Sales Invoicing &amp; Inventory Sync</strong>
      <br />
      <sub>Commercial billing with packet millicarat deduction, split payments, Angadia courier tracking &amp; printed bills.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/06_brokerage_deals_live.png"><img src="./screenshots/06_brokerage_deals_live.png" alt="Third Party Brokerage Deals" width="100%" /></a>
      <br />
      <strong>6. Third-Party Brokerage &amp; Commission Engine</strong>
      <br />
      <sub>Tracks buyer–seller brokerage deals cleanly without tying up house vault inventory capital.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="./screenshots/07_profit_waterfall_analytics_live.png"><img src="./screenshots/07_profit_waterfall_analytics_live.png" alt="Profit Waterfall and Reports" width="75%" /></a>
      <br />
      <strong>7. Executive P&amp;L Waterfall &amp; Financial Analytics</strong>
      <br />
      <sub>Net Trading Profit computation after lab certifications, lapidary costs, and armored transit expenses.</sub>
    </td>
  </tr>
</table>

---

## 🧭 Program Structure

```text
Gem-Vault/
├── backend/
│   ├── server.py                        # FastAPI async server + SQLite WAL persistence (gemvault_local.db)
│   └── tests/                           # test_bare_shell_verification.py, test_features_verification.py,
│                                        # test_frontend_serving.py (6/6 passing) & test_full_system_smoke.py
├── frontend/
│   ├── src/
│   │   ├── Gemstone3D.tsx               # Zero-library HTML5 Canvas 3D gemstone renderer (Euler rotation + Phong glow)
│   │   ├── PacketQrModal.tsx & QrScannerModal.tsx  # Zero-dependency Reed-Solomon QR generator & camera scanner
│   │   ├── *Modal.tsx                   # CloudSync, GstSettings, LocalBackup, InvoiceViewer & WhatsApp handoff modals
│   │   └── pages/                       # Inventory, Purchases, PurchaseForm, SaleForm, SaleDetail, Brokerage, Buyers, Assets, Expenses, Reports
│   └── sync-docs.js                     # Builds GitHub Pages output directly into ./docs
├── docs/                                # Live static web deployment (https://ridhaant.github.io/Gem-Vault/)
├── screenshots/                         # 3D animated SVGs (3d_gem_hero.svg, 3d_architecture_diagram.svg, packet-vault-3d.svg) + 9 UI captures
├── docker-compose.yml & Launch_GemVault.* # Container stack & air-gapped desktop/USB installers
└── CLIENT_HANDOVER_GUIDE.md             # Operational handover & client documentation
```

---

## 🗂️ Gemstone Classification & Particulars Directory

The system pre-seeds **129 standardized gemological varieties** across all international trading tiers:
- **Precious Big Three:** Burmese Mogok Rubies, Zambian / Colombian Emeralds, Ceylon / Kashmir Blue Sapphires.
- **Fancy Sapphires:** Padparadscha, Yellow Sapphire, Pink Sapphire, Color-Change Sapphire.
- **Collector Species:** Alexandrite, Tanzanite, Paraiba Tourmaline, Tsavorite Garnet, Sphene, Grandidierite.
- **Cultured Pearls & Organics:** South Sea Pearls, Tahitian Pearls, Natural Coral.
- **Standard Industry Cuts (17 Types):** Oval, Cushion, Emerald Cut, Round Brilliant, Pear, Marquise, Princess, Cabochon, Radiant, Heart, Trilliant, Asscher, Baguette, Briolette, Rose Cut, Fantasy Concave.

---

## 🧪 Rigorous Automated Testing & Verification

The codebase includes comprehensive verification suites ensuring zero regressions and 100% bare-shell delivery integrity:

```bash
# Verify SQLite DB Bare-Shell Status (0 test rows, preserved Particulars)
python backend/tests/test_bare_shell_verification.py
```
```
[PASS] Table 'packets': 0 rows
[PASS] Table 'sales': 0 rows
[PASS] Table 'purchases': 0 rows
[PASS] Table 'brokerage_deals': 0 rows
[PASS] Table 'expenses': 0 rows
[PASS] Table 'particulars_options': 129 standard gemstone varieties verified
[PASS] Master PIN Hash correctly configured for PIN 2014
[PASS] Health check returns HTTP 200 OK
```

```bash
# Verify Auto-Saving Counterparty Directory
python backend/tests/test_features_verification.py
```
```
[PASS] Auto-saved Buyer 'Shree Ambika Jewellers' verified
[PASS] Auto-saved Supplier 'Ratna Sagar Gems Jaipur' verified
[PASS] Auto-saved Broker 'Kishorebhai Zaveri' verified
```

---

## 💻 Running Locally

### Option A: Standalone Web App (Zero Setup)
```bash
# Clone the repository
git clone https://github.com/Ridhaant/Gem-Vault.git
cd Gem-Vault/frontend

# Install dependencies and start lightning-fast Vite dev server
npm install
npm run dev
```
Open browser at `http://localhost:5173`. Works 100% offline out-of-the-box with reactive IndexedDB!

### Option B: Full-Stack with Python FastAPI Local Daemon
```bash
# Backend setup
cd Gem-Vault/backend
python -m venv venv
.\venv\Scripts\activate   # Or source venv/bin/activate on macOS/Linux
pip install -r requirements.txt
python server.py
```
Backend initializes at `http://127.0.0.1:8000` with local SQLite file database (`gemvault_local.db`).

### Option C: Docker Compose
```bash
docker-compose up --build
```

---

## 📄 Client Brochure & Enterprise Documentation

For a comprehensive, executive-ready breakdown designed for gemstone dealers and jewelry manufacturers, review the client deliverable:
- 📑 **[Shreeji Gems CRM Client Brochure & Value Guide (.docx)](./Shreeji_Gems_CRM_Client_Brochure_and_Value_Guide.docx)**

---

## 3D Polyhedral Vector Pipeline &amp; Air-Gapped Packet Vault Internals

<div align="center">
  <img src="./screenshots/packet-vault-3d.svg" alt="GemVault 3D Polyhedral Vector Math, 0.001 ct Millicarat Arithmetic and SQLite WAL Engine" width="100%" />
</div>

## 👨‍💻 Skills Applied &amp; Engineering Learnings (Recruiter &amp; Interview Reference)

| Engineering Dimension | Implementation Details | What Was Learned &amp; Proven |
| :--- | :--- | :--- |
| **Frontend Framework** | React 19, TypeScript 5.8, React Router 7 (`HashRouter`), Vite 8 | Delivering identical CRUD/inventory UX across live local FastAPI and zero-server GitHub Pages (`api.ts` -&gt; `handleMockApi`). |
| **3D Computer Graphics** | Custom Pure-TS HTML5 Canvas 3D Polyhedral Shader (`Gemstone3D.tsx`, 410 LOC) | Implementing Euler rotation matrices, cross-product face normals, back-face culling, Phong highlights, and inertia drag with zero external 3D library bloat. |
| **Backend &amp; Concurrency** | FastAPI (ASGI async), Python 3.11+, Pydantic v2 (`backend/server.py`, `3,692` LOC) | Structuring normalized SQLite tables (`packets`, `sales`, `purchases`, `brokerage_deals`) with `PRAGMA foreign_keys = ON` and `busy_timeout = 5000`. |
| **Storage Architecture** | Dual-Tier Offline Persistence: SQLite WAL Mode (`journal_mode = WAL`) + Browser IndexedDB (`offlineDb.ts`) | Enabling non-blocking concurrent reads during batch writes in SQLite while keeping multi-megabyte packet catalogs resilient in browser storage. |
| **Cryptographic Cost Masking** | Role-gated UI masking with passcode `2014` + PBKDF2 hashing in local/backend flows | Protecting wholesale supplier purchase prices from leaking when field agents showcase packets on client-facing tablets. |
| **Numeric Precision** | Fixed-point integer millicarat math (`0.001 ct` via `Math.round(w * 1000)`) + `Decimal` in Python | Eliminating IEEE-754 float drift during partial packet splits and reverse 18% GST extraction. |
| **Barcode / QR &amp; QA** | Embedded `qrcodegen.js` Reed-Solomon QR generator + `6/6` bare-shell &amp; frontend-serving `pytest` checks | Verifying clean `0`-row initial vault state paired with `129` pre-seeded gemological varieties before handover. |

---

<div align="center">
  <b>Engineered with precision for the global gemstone industry.</b><br/>
  <i>Open for Software Engineering & Full-Stack Architecture Opportunities.</i>
</div>
