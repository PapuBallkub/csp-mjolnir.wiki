# User Guide

**GIPDP** (*Government IT Procurement Discovery Platform*) turns 30–60 page scanned Thai government TOR PDFs into structured, plain-language Thai summaries — with historical price comparisons, lock-specification risk flags, amendment tracking, and personalized capability matching.

> **Discovery Only:** GIPDP helps you evaluate opportunities faster, **not** submit bids or interpret law. Always inspect the original TOR document and submit official bids through [e-GP (`gprocurement.go.th`)](https://www.gprocurement.go.th).

---

## 1. Public Discovery Features (No Account Required)

All discovery, analysis, and watchdog pages are open to every visitor without signing in (`NFR-17`, `AGENTS.md §3`).

| Route | Feature | What You Can Do |
| :--- | :--- | :--- |
| **`/`** | Landing & Showcase | Overview of platform capabilities, interactive scanned-PDF vs. normalized-summary preview, and quick entry to `/search` |
| **`/search`** | TOR Catalog & Search (`FR-10`, `FR-11`, `FR-15`) | Search by keyword and filter by **status**, **budget range**, **submission deadline**, **tech stack**, **agency**, and **lock-spec risk** (`ซ่อนความเสี่ยงสูง`). Signed-in users can also switch to **Match View** (`เรียงตามความเหมาะสม`). |
| **`/tor/[id]`** | Normalized TOR Detail (`FR-10`, `FR-16`, `FR-19`–`21`) | Inspect full structured summaries across 4 tabs without opening the PDF, verify source quotes & page locations, open the **in-browser PDF preview**, or jump to the official e-GP listing. |
| **`/watchdog`** | Historical Price & Risk Dashboard (`FR-16`, `FR-19`–`21`) | Analyze historical ราคากลาง trends (monthly/quarterly median & mean within ±15%), Circular ว 214 lock-spec breakdowns, and drill-down evidence tables. |

### Understanding Status & Risk Badges

- **Lifecycle Status (`FR-15`, `ADR-0019`):**
  - `Draft` (`B0`): Draft TOR open for public hearing.
  - `Open` (`D0`): Active invitation to bid.
  - `Awarded` (`W0`/`W2` or signed contract on `data.go.th`): Winner announced.
  - `Cancelled` (`D1`/`W1`): Invitation or winner announcement cancelled.
  - `Closed` *(inferred by platform)*: Past submission deadline with no agency update yet.
  - *`Amended` (overlay badge):* Appears alongside the active status when e-GP sends `D2` or when the downloaded document package changes.

- **Price Reality Check (`FR-19`, `FR-20`, `ADR-0021`, `ADR-0024`, `ADR-0044`):**
  - Compares the project's ราคากลาง (or budget fallback) against up to 5 comparable concluded historical projects matched on system archetype, complexity tier, tech stack, and categories — bounded by a 10× scale sanity window and enterprise tier isolation.
  - **±15% Band:** Within ±15% of peer median is considered normal market variation; above +15% or below -15% is highlighted neutrally with the exact Baht/percentage difference and sample size (`reliability: 'none' | 'low' | 'sufficient'`).

- **Circular ว 214 Lock-Spec Risk (`FR-21`, `ADR-0035`):**
  - Checks 3 statutory competition criteria (35 pts each, capped at 100):
    1. **Vendor Lock-in (ว 214 ข้อ 1.3):** Manufacturer Authorization Form (MAF) demanded on software development/integration tenders.
    2. **Qualification Barrier (ว 214 ข้อ 2):** Single-contract prior experience exceeding **50%** of budget/ราคากลาง.
    3. **Specification Tailoring (ว 214 ข้อ 3):** Proprietary platform/OS/DB versions (Windows Server, RHEL, Oracle) specified without *"หรือเทียบเท่า"* ("or equivalent").
  - **Risk Tiers:** `< 35` Low Risk · `35–69` Medium Risk · `≥ 70` High Risk *(always shown with verbatim source quote and page reference; never accuses agencies of wrongdoing)*.

---

## 2. Authenticated Bidder Features (Free Account)

Sign in via `/auth` using either **Email + Password** (requires email confirmation, `ADR-0041`) or **Sign in with Google** (`FR-09`).

| Route | Feature | What You Can Do |
| :--- | :--- | :--- |
| **`/profile`** | Capability Profile (`FR-12`, `FR-13`, `ADR-0033`) | Save **technical skills** (or submit new Technology/Certification requests), **budget min/max**, **max past single-contract value**, **legal entity type** (นิติบุคคล / บุคคลธรรมดา), **preferred archetypes**, **certifications**, and **alert preferences**. |
| **`/search`** *(Match Mode)* | 6-Factor Profile Match Score (`FR-13`) | Ranks open TORs (`0–100`) using Tech Stack (40%), Budget Fit (20%), System Archetype (15%), Past Portfolio Fit (10%), Legal Entity Fit (10%), and Certifications (5%), displaying strengths and qualification warnings. |
| **`/watchlist`** | Saved Opportunities & Diffs (`FR-17`, `FR-18`) | Bookmark up to 200 TORs and spot which deadlines, reference prices, statuses, or documents changed **after** you saved them. |
| **`/notifications`** | In-App Alert Feed & Email Digests (`FR-14`, `FR-18`) | Filter unread alerts (`match`, `amendment`, `status_change`, `deadline`), open frozen historical snapshot views (`/notifications/[id]`), and jump to notification settings (`#notification-settings`). Email digests are **opt-in only** (PDPA) with 1-click HMAC unsubscribe links. |
| **`/account`** | Account & Password Management (`ADR-0042`) | Change your password (or request a link to add a password to a Google-only account). Hidden or not required when signed out. |
