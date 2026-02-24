# Zuma Operations Cockpit — Roadmap
> Internal dashboard for Zuma Indonesia Operations Department. Dark-themed command center for daily KPI tracking across all OPS sub-teams.
> 
> **Status:** Planning complete. Execution not started.  
> **Last updated:** 2026-02-25  
> **Sources:** Notion OPS Dept HQ, OPS Scorecard Q1 2026 (Google Sheet), PostgreSQL `openclaw_ops` DB schema (84 tables fully explored)

---

## 1. Overview

### What this is

A single web application (`ops-cockpit`) that serves the entire OPS Department at Zuma Indonesia as their daily operational command center. Every team member sees their own KPIs, live from the database.

### Who it serves

| Role | Person(s) | Primary KPIs |
|------|-----------|-------------|
| Merchandiser | Bagus | FB (WHS), Stock Composition T1/T2/T3, Sell-through, Dead Stock T4/T5 |
| Allocation Planner | Virra | FF Global, FB (WHJ/WHB), Planogram Gap (RO/Surplus alerts), Logistic cost/pair |
| Purchasing | Citra | Lead Time PO On-Time, Price change tracking |
| Branch Support | Fifi | Meeting Execution Rate, Branch Support Score |
| IC & Compliance | Galuh, Nabila | SO L1/L3 Schedule, Compliance Rate |
| CI Team | Nisa, Wafi, Wayan | New System Live, Bug Rate |
| Operations Manager | Dini | All-team overview, OKR progress |

### Q1 2026 OKR Objective
> *"Meningkatkan efektivitas operasional Branch melalui optimasi stok, kepatuhan SOP, dan dukungan sistem yang lebih baik"*

**Key Results:**
- KR1: FF ≥ 70%, FB ≥ 70%, Dead Stock turun ≥ 10% dari Q4 2025
- KR2: SO L1/L3 ≥ 90%, Compliance ≥ 90%
- KR3: Meeting Rate ≥ 90%, Sales Achievement ≥ 95%
- KR4: New System Live ≥ 2, System Adoption ≥ 80%

### Architecture
- **Single app** — `ops-cockpit` on Vercel (sin1 / Singapore region for ~10ms DB latency)
- **No separate merch app** — All OPS sub-roles in one place
- **Shared password auth** — No individual accounts
- **Tech stack** — Next.js 15+, React 19, TypeScript, Tailwind CSS, SWR, Chart.js, pg
- **Database** — PostgreSQL `openclaw_ops` at VPS Jakarta (76.13.194.120)
- **Desktop only** — Responsive to aspect ratio, no mobile layout
- **TDD** — Vitest (unit) + Playwright (E2E) from day 1

---

## 2. Role Deep-Dives

### Bagus — Merchandiser (GLOBAL / STRATEGIC)

Bagus operates at the **global assortment level**. His job is to ensure Zuma's entire product portfolio is healthy across all channels.

**Core responsibilities:**
- Creates and reviews **planograms** for each store (monthly review cycle)
- Decides **Purchase Orders (PO)** based on global stock gap analysis — "what is Zuma missing across all channels?"
- Owns **tiering review** — classifies articles into T1/T2/T3/T4/T5/T8 based on sales velocity
- Manages **T8 new launch pipeline** — T8 articles are in their first 3 months; after 3 months Bagus reviews and reclassifies to T1/T2/T3
- Builds **promo decisions** and monitors promo effectiveness
- Coordinates with Citra (Purchasing) for PO decisions, and R&D/Product Dev for T8 launches

**Tier System (T1-T8):**
| Tier | Description | Policy |
|------|-------------|--------|
| T1 | Fast Moving — top 50% by sales (Pareto) | Active replenishment |
| T2 | Secondary Fast Moving — next 20% | Active replenishment |
| T3 | Tertiary — not fast moving | Active replenishment |
| T4 | Discontinue & Slow Moving — clearance | Clearance only |
| T5 | Dead Stock — no sales | Clearance only |
| T8 | New Launch — first 3 months | Evaluation; reclassified after 3 months |

**Dashboard needs:**
- Global stock composition by tier (T1/T2/T3/T4/T5/T8) across WHS + branches
- FB (WHS) — Full Box rate at Warehouse Pusat
- Dead Stock tracker — T4+T5 pairs total vs target (≤ 25,000 pairs)
- Sell-through rate by tier (approx — see data gap note)
- T8 pipeline — new launches, days since launch, pending reclassification alerts
- Article-level drill-down — which SKUs are over/under-performing within each tier
- Planogram effectiveness — stock turnover vs planogram recommendation

**Data sources confirmed:**
- `core.stock_with_product` — 1.66M rows, tier field available ✅
- `mart.ff_fa_fs_daily` — FB (WHS = Jatim branch) ✅
- `mart.sku_portfolio` — 598 articles with tier + 12-month trend ✅
- `portal.planogram` — 7,007 rows, 41 stores, `rekomendasi_pairs` + `rekomendasi_box` ✅
- `mart.sto_analysis` — 50,755 rows, `current_stock` per SKU per store ✅ (but `avg_monthly` column is not computed — see gap)

---

### Virra — Allocation Planner (LOCAL / OPERATIONAL)

Virra operates at the **stock flow level**. Her job is "opar-oper stock" — moving stock across the supply chain so every store is at planogram level.

**Stock flow she manages:**
```
Warehouse Pusat (WHS Jakarta)
  ├── → WHB (Bali Warehouse) → Bali Branch stores
  ├── → WHJ (Jakarta Warehouse) → Jakarta Branch stores  
  ├── → Branch Sumatra (via transfer)
  ├── → Branch Sulawesi (via transfer)
  └── ↔ Inter-store transfers (any direction)
```

**Decision logic (planogram-driven):**
- **Stock < planogram recommendation** → trigger **RO** (Replenishment Order — by Box or by Protol from Gudang)
- **Stock > planogram recommendation** → trigger **surplus pull** (pulled to gudang, redirected to better-fit store/channel)

**Dashboard needs:**
- **Planogram gap view** — per store per article: `current_stock` vs `rekomendasi_pairs`, gap = over/under, action flag (URGENT_RO / RO_NEEDED / SURPLUS_PULL / OK)
- **In-transit tracker** — active transfers from `core.item_transfer`, status breakdown (pending / in transit / received)
- **Warehouse flow map** — top transfer routes (WHS ↔ WHJ, WHS ↔ WHB, etc.) with volume and status
- **FF/FB by branch** — Full Floor and Full Box per branch (Jakarta branch = WHJ, Bali branch = WHB)
- **Surplus alert** — stores exceeding planogram by > 50% (trigger surplus pull)
- **RO alert** — stores below planogram by > 50% (trigger urgent RO)
- **Logistic cost tracker** — cost per pair from `raw.accurate_logistics_ddd` (see gap note on linking)

**Data sources confirmed:**
- `portal.planogram` — 7,007 rows, 41 stores, `rekomendasi_pairs` + `rekomendasi_box` per article ✅
- `mart.sto_analysis` — `current_stock` per (store, kode, size) — 50,755 rows ✅
- `core.item_transfer` — 203,079 rows, UNION of all entity item transfers ✅
- `raw.accurate_item_transfer_ddd` — 203K rows, statuses: `Diterima Seluruhnya`, `Sedang dikirim`, `-` ✅
- `mart.ff_fa_fs_daily` — FF/FB per branch daily ✅
- `raw.accurate_logistics_ddd` — 3,593 rows, has `amount` and `total_amount` but NO direct link to transfer_number ⚠️

**Planogram coverage note:** `portal.planogram` covers 41 stores across 8 areas (Bali 1/2/3, Jakarta, Jatim, Lombok, Sulawesi, Sumatera) — NOT just Jatim. `portal.temp_portal_plannogram` (2,568 rows, all TEXT columns) is a staging/draft table — NOT for production use.

---

## 3. Full Metrics Map

### Shared Metrics (visible to all OPS team members)

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| FF Global (Full Floor) | ≥ 70% | `mart.ff_fa_fs_daily` | ✅ Ready |
| FB Global (Full Box) | ≥ 70% | `mart.ff_fa_fs_daily` | ✅ Ready |
| Sales Achievement | ≥ 95% | `mart.sales_by_store` | ✅ Ready |

### Bagus — Merchandiser

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| Full Box — FB (WHS) | ≥ 70% | `mart.ff_fa_fs_daily` (Jatim branch) | ✅ Ready |
| Stock Composition T1 (WHS) | ≥ 70% | `core.stock_with_product` + tier filter | ✅ Ready |
| Stock Composition T2 (pairs) | TBD | `core.stock_with_product` | ✅ Ready |
| Stock Composition T3 (pairs) | TBD | `core.stock_with_product` | ✅ Ready |
| Sell-through T1/T2/T3 (%) | 30% | Proxy from `core.sales_with_product` + `mart.sto_analysis` | ⚠️ Approx only |
| Dead Stock T4-T5 (pairs) | ≤ 25,000 | `core.stock_with_product` tier IN ('T4','T5') | ✅ Ready |
| T8 Pipeline — New Launch count | — | `core.stock_with_product` tier = 'T8' | ✅ Ready |
| Planogram Effectiveness (turnover) | TBD | `portal.planogram` + `mart.sto_analysis` (needs enrichment view) | ⚠️ Needs MV |

> ⚠️ **Sell-through note:** True ST requires Ringkasan Mutasi Gudang (Saldo Awal/Masuk/Keluar). This data is NOT in VPS DB. Proxy formula: `sales_qty / (avg_stock + sales_qty)`. Will show "Approx ST" label in UI.

### Virra — Allocation Planner

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| Full Floor — FF (%) | ≥ 70% | `mart.ff_fa_fs_daily` | ✅ Ready |
| Full Box — FB (WHJ & WHB) | ≥ 70% | `mart.ff_fa_fs_daily` (Jakarta/Bali branches) | ✅ Ready |
| Planogram Gap — RO alerts | — | `portal.planogram` + `mart.sto_analysis` → enrichment view | ⚠️ Needs MV |
| Planogram Gap — Surplus alerts | — | `portal.planogram` + `mart.sto_analysis` → enrichment view | ⚠️ Needs MV |
| In-transit transfers (count) | — | `core.item_transfer` status = 'Sedang dikirim' | ✅ Ready |
| Transfer volume by route | — | `raw.accurate_item_transfer_ddd` GROUP BY from/to warehouse | ✅ Ready |
| Surplus Stock (pairs over planogram) | TBD | Derived from planogram gap view | ⚠️ Needs MV |
| Logistic cost/pair (outercity) | TBD | `raw.accurate_logistics_ddd` (no direct link to pairs) | ⚠️ Partial |
| Logistic cost/pair (innercity) | TBD | `raw.accurate_logistics_ddd` | ⚠️ Partial |

### Citra — Purchasing

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| Lead Time PO On-Time (%) | ≥ 90% | `raw.accurate_purchase_order_ddd` | ✅ Ready |
| Kenaikan Harga Produk (count) | Minimize | `portal.hpprsp` + change log | ⚠️ Partial |

### Fifi — Branch Support Specialist

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| Meeting Execution Rate (%) | ≥ 90% | **Manual input only** | ❌ No DB |
| SPG Achievement Report SLA (%) | TBD | **Manual input only** | ❌ No DB |
| Branch Support Evaluation (%) | ≥ 90% | **Manual input only** | ❌ No DB |
| Notion Branch Monitor SLA (%) | TBD | **Notion API** (query task completion) | 🔬 Possible |

### Galuh & Nabila — IC & Compliance

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| Realisasi Schedule SO L1 (%) | ≥ 90% | `mart.stock_opname_l2_daily` | ✅ Ready |
| Realisasi Schedule SO L3 (%) | ≥ 90% | TBD — may need new ETL | ⚠️ Unknown |
| Realisasi Schedule Compliance (%) | ≥ 90% | **Manual input only** | ❌ No DB |
| Realisasi SOP yang tidak dijalankan | ≥ 80% | **Manual input only** | ❌ No DB |

### Nisa, Wafi, Wayan — CI Team

| Metric | Target | DB Source | Status |
|--------|--------|-----------|--------|
| New System Live (count) | ≥ 2 | **Manual input only** | ❌ No DB |
| Adoption Rate Sistem Baru (%) | ≥ 80% | **Manual input only** | ❌ No DB |
| Error/Bug Rate (%) | ≤ 5% | Application error logs (future) | 🔬 Future |

---

## 4. Build Phases

> **Key principle:** Build foundation once, extend incrementally. All sub-team dashboards share the same infrastructure.

---

### Phase 0 — Foundation (est. 3-4 days)
*Prerequisite for all phases. From approved `.sisyphus/plans/ops-cockpit.md` Wave 0-1.*

**Milestones:**
- [ ] Next.js project scaffold with TypeScript, Tailwind, Vitest
- [ ] PostgreSQL connection singleton + connection pool (sin1 region)
- [ ] Shared password auth (cookie-based)
- [ ] App layout shell — dark theme, sidebar navigation
- [ ] Design tokens — color system, typography, spacing
- [ ] SWR data fetcher + error handling
- [ ] `mart.mv_ops_daily_summary` materialized view created on VPS
- [ ] `mart.v_planogram_gap` enrichment view created on VPS (see SQL below)
- [ ] `portal.store_coordinates` table created (for map bonus)
- [ ] CI/CD to Vercel (sin1 Singapore region)

**Deliverable:** Blank shell app, live on Vercel, DB connected, auth working.

**VPS Views to create before coding:**
```sql
-- Planogram gap view (enables Virra's RO/surplus dashboard + Bagus's planogram effectiveness)
CREATE OR REPLACE VIEW mart.v_planogram_gap AS
SELECT 
  p.store_name,
  p.article_mix AS kode_mix,
  p.article,
  p.tier,
  p.rekomendasi_pairs,
  p.rekomendasi_box,
  COALESCE(SUM(s.current_stock), 0) AS current_stock,
  COALESCE(SUM(s.current_stock), 0) - p.rekomendasi_pairs AS stock_gap,
  CASE 
    WHEN COALESCE(SUM(s.current_stock), 0) < p.rekomendasi_pairs * 0.5 THEN 'URGENT_RO'
    WHEN COALESCE(SUM(s.current_stock), 0) < p.rekomendasi_pairs THEN 'RO_NEEDED'
    WHEN COALESCE(SUM(s.current_stock), 0) > p.rekomendasi_pairs * 1.5 THEN 'SURPLUS_PULL'
    ELSE 'OK'
  END AS action_flag
FROM portal.planogram p
LEFT JOIN mart.sto_analysis s 
  ON s.store_name = p.store_name AND s.kode = p.article_mix
GROUP BY p.store_name, p.article_mix, p.article, p.tier, p.rekomendasi_pairs, p.rekomendasi_box;
```

---

### Phase 1 — Shared Metrics Dashboard (est. 3-4 days)
*The "command center" homepage visible to ALL OPS team members.*

**Milestones:**
- [ ] `/` homepage — national scorecards: FF Global, FB Global, Sales Achievement
- [ ] Sparkline charts — 30-day trend for each shared metric
- [ ] Filter bar — branch selector, date range picker
- [ ] `/api/dashboard` route — aggregated daily summary
- [ ] `/api/sales` route — `mart.sales_by_store` queries
- [ ] Data freshness indicator ("Updated 5h ago")
- [ ] Branch drill-down page — per-branch scorecard comparison
- [ ] Store-level table — sortable, with achievement status badges

**Data sources:** `mart.ff_fa_fs_daily`, `mart.sales_by_store`, `mart.mv_ops_daily_summary`

**Deliverable:** Live homepage showing FF/FB/Sales for all branches. Dini and area supervisors can use immediately.

---

### Phase 2 — Stock & Inventory Metrics (est. 4-5 days)
*Unlocks Bagus's individual KPI tracking.*

**Milestones:**
- [ ] `/stock` page — global stock health overview
- [ ] Stock composition widget — T1/T2/T3/T4/T5/T8 breakdown by warehouse (WHS, WHJ, WHB)
- [ ] Dead Stock tracker — T4+T5 pairs total, trend chart, target line (25,000 pairs)
- [ ] T8 pipeline table — new launch articles, days since launch, reclassification due date
- [ ] Sell-through widget — proxy ST% by tier (labeled "Approx ST — formula: sales / [avg stock + sales]")
- [ ] STO analysis table — per-store/article turnover rate (fast/slow movers)
- [ ] `/api/stock` route — `core.stock_with_product`, `mart.sto_analysis` queries
- [ ] Bagus scorecard section — FB (WHS), Stock Composition, Dead Stock, Sell-through, T8 pipeline

**Data sources:** `core.stock_with_product`, `mart.sto_analysis`, `mart.sku_portfolio`, `portal.store`

**Deliverable:** Bagus can see all his individual KPIs. Dead Stock and Stock Composition are live-tracked.

> [DUMMY] **T8 reclassification alert** — "Article X is T8 for 87 days — review due" logic requires knowing the T8 designation date. If `portal.kodemix` does not have a `tier_assigned_at` timestamp, this will use a dummy static date (CURRENT_DATE - 87) as placeholder. **Must confirm with Bagus whether tier date is tracked.**

---

### Phase 3 — Allocation Dashboard (est. 4-5 days)
*Virra's planogram-driven allocation command center.*

**Milestones:**
- [ ] `/allocation` page — Virra's main view
- [ ] Planogram gap table — per store per article: current stock vs `rekomendasi_pairs`, gap %, action flag (URGENT_RO / RO_NEEDED / SURPLUS_PULL / OK)
- [ ] Virra scorecard section — FF (all branches), FB (WHJ/WHB)
- [ ] In-transit transfer tracker — active transfers by route, status breakdown (pending / Sedang dikirim / Diterima Seluruhnya)
- [ ] Warehouse flow summary — top 10 routes by transfer volume (WHS→WHJ, WHS→WHB, etc.)
- [ ] Surplus alert panel — articles/stores with stock > 150% of planogram
- [ ] RO alert panel — articles/stores with stock < 50% of planogram
- [ ] Logistic cost tracker — total cost from `raw.accurate_logistics_ddd` by period
- [ ] `/api/allocation` route — `mart.v_planogram_gap`, `core.item_transfer` queries
- [ ] `/api/transfers` route — `raw.accurate_item_transfer_ddd` grouped by route/status

**Data sources:** `mart.v_planogram_gap` (Phase 0 view), `core.item_transfer`, `raw.accurate_item_transfer_ddd`, `mart.ff_fa_fs_daily`, `raw.accurate_logistics_ddd`

**Deliverable:** Virra can see planogram gap for all 41 stores, active transfers, and RO/surplus action flags.

> [DUMMY] **Logistic cost per pair** — `raw.accurate_logistics_ddd` has `amount` (IDR total) but no direct link to item count or transfer_number. Will show **total logistics cost by period** as a proxy. Per-pair cost requires manual input of pair count shipped per expense. **Must confirm cost attribution method with Virra/Citra.**

> [DUMMY] **Planogram coverage** — `portal.planogram` covers 41 stores. The remaining ~285 stores (out of 326 total) have no planogram data. For those stores, planogram gap table will show "No planogram" status. Dashboard should clearly mark unplanned stores.

---

### Phase 4 — Operations & Purchasing (est. 3 days)
*Citra's purchasing metrics + IC team's compliance tracking + manual input forms.*

**Milestones:**
- [ ] Citra scorecard — Lead Time PO On-Time %, price change log
- [ ] PO tracking page — `/purchasing` — active POs, status breakdown, lead time trend
- [ ] IC Team scorecard — SO L1/L3 schedule completion
- [ ] SO schedule tracker — `mart.stock_opname_l2_daily` compliance rate
- [ ] `/api/purchasing` route — `raw.accurate_purchase_order_*` queries
- [ ] **Manual input forms** — meeting execution rate (Fifi), compliance scores (IC Team), new system live (CI Team)
- [ ] RO monitoring — `core.item_transfer` — warehouse transfers by branch/date
- [ ] Fifi scorecard — manual-input KPIs displayed

**Data sources:** `raw.accurate_purchase_order_*`, `mart.stock_opname_l2_daily`, `core.item_transfer`

**Deliverable:** Citra and IC Team can track their KPIs. Branch meeting execution can be manually logged.

> [DUMMY] **SO L3 metric** — `mart.stock_opname_l2_daily` table confirmed, but L3-level coverage is uncertain. Will display L1 data confirmed-ready; L3 shows `[DATA PENDING — confirm with Galuh/Nabila]` placeholder. **Must verify with IC Team.**

> [DUMMY] **Fifi / CI Team metrics** — No DB source. Will use a simple `ops_manual_inputs` table (store: metric name, value, period, entered_by, entered_at). Schema to be created in Phase 0 as part of VPS setup.

---

### Phase 5 — Assortment Performance (est. 3-4 days)
*Product-level analytics for Bagus's planogram decisions.*

**Milestones:**
- [ ] `/assortment` page — product performance by tier/series/gender
- [ ] SKU portfolio table — `mart.sku_portfolio` — 598 articles with 12-month trend
- [ ] Top products by store — `mart.top_products_by_place`
- [ ] Article-level drill-down — sales/stock/turnover per article
- [ ] Tier composition analysis — T1/T2/T3 revenue mix vs stock mix
- [ ] `/api/products` route — `mart.sales_by_product`, `mart.sales_by_article`
- [ ] Slow-mover alert — articles with turnover > 3 months in any store
- [ ] Planogram review panel — Bagus can see planogram per store and current stock (read-only — no editing in cockpit)

**Data sources:** `mart.sku_portfolio`, `mart.sales_by_product`, `mart.sales_by_article`, `mart.top_products_by_place`, `portal.planogram`

**Deliverable:** Bagus can identify which articles need planogram adjustment or tier reclassification. Input for next RO cycle.

---

### Phase 6 — Map Feature (Bonus, est. 3-4 days)
*Visual store network overlay — nice-to-have, NOT core.*

> ⚠️ Build only after Phase 1-5 are stable and users are satisfied.

**Milestones:**
- [ ] Seed `portal.store_coordinates` with lat/lng for all 326 stores
- [ ] 2D Indonesia map — CartoDB Dark Matter tiles, store pins colored by achievement
- [ ] Click store on map → open store detail panel (FF/FB/Sales/Stock)
- [ ] Filter by branch, metric threshold (e.g., "show stores with FF < 70%")

**Data sources:** `portal.store_coordinates` (to be created), `mart.ff_fa_fs_daily`, `mart.sales_by_store`

---

### Phase 7 — Polish & OKR Tracker (est. 2 days)
*Scorecard aggregation + end-of-quarter reporting view.*

**Milestones:**
- [ ] `/okr` page — Q1 2026 OKR progress tracker (read-only, targets from Google Sheet)
  - KR1: Inventory Optimization (FF/FB/Dead Stock)
  - KR2: Inventory Accuracy (SO L1/L3, Compliance)
  - KR3: Branch Support (Meeting Rate, Sales Achievement)
  - KR4: System Improvement (New System Live, Bug Rate)
- [ ] Individual scorecard view per OPS team member (Q1 2026 format from scorecard)
- [ ] Monthly snapshot — print-friendly scorecard
- [ ] Error states + loading skeletons for all pages
- [ ] Responsive tuning (widescreen, ultrawide)

---

## 5. Data Gaps & Dummy Data Log

### ⚠️ Known data gaps (as of Feb 2026)

| Gap | Impact | Workaround | Phase |
|-----|--------|------------|-------|
| **Sell-through (ST%)** — No Ringkasan Mutasi Gudang in VPS | Can't calculate true ST | Proxy: `sales / (avg_stock + sales)`. Label as "Approx ST" | Phase 2 |
| **`mart.sto_analysis.avg_monthly` not computed** | Can't use turnover for RO trigger logic | Compute from `core.sales_with_product` in enrichment view | Phase 0/3 |
| **Planogram covers 41/326 stores only** | 285 stores have no planogram data | Show "No planogram" status in gap table. Work with Bagus to expand coverage. | Phase 3 |
| **Logistic cost not linked to transfer pairs** | Can't calculate cost/pair directly | Show total logistics cost by period. Flag as `[DUMMY - needs per-pair attribution]` | Phase 3 |
| **SO L3 data** — Unclear if `mart.stock_opname_l2_daily` covers L3 | IC Team's L3 metric may be blank | Show L3 as `[DATA PENDING]` placeholder; confirm with Galuh/Nabila | Phase 4 |
| **Meeting Execution Rate** — No DB table | Fifi's metric is manual | `ops_manual_inputs` table + input form in cockpit | Phase 4 |
| **Compliance Rate** — No DB table | IC Team compliance audit is manual | `ops_manual_inputs` table + input form | Phase 4 |
| **New System Live / Bug Rate** — No DB table | CI Team metrics are manual | `ops_manual_inputs` table + input form | Phase 4 |
| **T8 tier_assigned_at timestamp** — May not be tracked | Can't compute days-since-T8-launch | Dummy: use `portal.kodemix.created_at` if exists, else static placeholder | Phase 2 |
| **Store coordinates** — `portal.store_coordinates` doesn't exist | Map feature blocked | Seed 326 store lat/lngs before Phase 6 | Phase 6 |
| **Item transfer RO metadata** — No RO ID, approval status, expected delivery date | Can't track individual RO lifecycle | Show transfer count/volume only; RO app (Supabase) linkage is future work | Phase 3 |

### [DUMMY] Summary — Items to verify before release

1. **Logistic cost/pair** (Phase 3) — `raw.accurate_logistics_ddd.amount` is total IDR per expense entry; no link to pair count. Dashboard shows total cost. To show cost/pair, need: `amount / total_pairs_shipped_that_period`. **Action: Ask Virra/Citra how they calculate cost/pair today.**

2. **T8 reclassification due date** (Phase 2) — if `portal.kodemix` has no `tier_changed_at`, the 3-month clock cannot be computed. Dashboard will show "N/A" for days-since-launch until data is confirmed. **Action: Ask Bagus if T8 launch dates are tracked anywhere.**

3. **SO L3 coverage** (Phase 4) — `mart.stock_opname_l2_daily` confirmed. L3 is unknown. **Action: Ask Galuh/Nabila if L3 schedule is tracked in same table or separate source.**

4. **Planogram gap for 285 stores without planogram** (Phase 3) — These stores will appear as "Uncovered" in Virra's allocation dashboard. **Action: Confirm with Bagus which stores are next to receive planogram data.**

5. **Fifi / IC Team / CI Team manual inputs** (Phase 4) — Will create `ops_manual_inputs` table in VPS. Schema: `(id, metric_name, value, period_month, period_year, entered_by, entered_at, notes)`. All manual KPIs write to this table. **[DUMMY TABLE — to be created in VPS Phase 4]**

---

## 6. Technical Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Framework | Next.js 15 + App Router | Consistent with iseller-dashboard (reference project) |
| Region | Vercel sin1 (Singapore) | VPS in Jakarta → sin1 = ~10ms latency vs 200-300ms with iad1 |
| Auth | Cookie-based shared password | Simple, no user management complexity |
| Charts | Chart.js | Already used in iseller-dashboard, proven |
| Data fetching | SWR | Cache + revalidation, consistent with reference project |
| Map tiles | CartoDB Dark Matter ONLY | Matches dark theme, approved tile source |
| Testing | Vitest (unit) + Playwright (E2E) | TDD from day 1 |
| Deployment | Vercel Pro (existing plan) | Already have 48+ projects, team configured |
| New VPS views | Max 2 materialized views | `mart.mv_ops_daily_summary` + `mart.v_planogram_gap` (regular view, not MV) |

---

## 7. Execution Plan

### Current state
- ✅ Foundation planning done
- ✅ DB schema fully explored (84 tables, all feature data confirmed)
- ✅ OPS scope locked (from Notion + Google Sheet scorecard)
- ✅ Role deep-dives complete (Bagus global/strategic, Virra local/operational)
- ✅ Planogram schema confirmed (41 stores, `portal.planogram` ready)
- ✅ Item transfer schema confirmed (203K rows, `core.item_transfer` ready)
- ✅ Logistics schema confirmed (`raw.accurate_logistics_ddd` — partial, gap documented)
- ✅ Approved Sisyphus work plan: `.sisyphus/plans/ops-cockpit.md` (30 tasks, Momus score 47/50)
- ❌ No code written yet

### How to start building

The approved plan at `.sisyphus/plans/ops-cockpit.md` covers **Phase 0 + Phase 1** fully (Foundation + Shared Metrics). Run:

```
/start-work
```

This executes the approved plan. The plan will need to be extended after Wave 3 to cover Phase 2-5 metrics.

### Recommended sequence

```
Phase 0 (Foundation)       → 3-4 days  → Vercel live ✅
Phase 1 (Shared KPIs)      → 3-4 days  → Dini + Area Supervisors can use ✅  
Phase 2 (Stock/Inventory)  → 4-5 days  → Bagus KPIs live ✅
Phase 3 (Allocation)       → 4-5 days  → Virra KPIs live ✅
Phase 4 (Ops/Purchasing)   → 3 days    → Citra + IC Team KPIs live ✅
Phase 5 (Assortment)       → 3-4 days  → Full merch analytics ✅
Phase 6 (Map bonus)        → 3-4 days  → Visual store overlay ✅ (optional)
Phase 7 (OKR/Polish)       → 2 days    → End-of-quarter scorecard view ✅
```

**Estimated total:** 25-33 working days (continuous build)

---

## 8. Out of Scope

- ❌ OKR setting / target editing (Phase 7 only shows progress, targets set in Google Sheet)
- ❌ Mobile layouts (desktop only)
- ❌ Individual user accounts (shared password)
- ❌ WebSocket / real-time push (SWR polling instead)
- ❌ Revenue/sqm metric (data not available)
- ❌ AI/ML predictions
- ❌ Gauge charts (sparklines + number cards preferred)
- ❌ More than 2 new materialized views on VPS
- ❌ Planogram editing in the cockpit (read-only — edits happen in the planogram app)
- ❌ Tier classification editing in the cockpit (read-only — Bagus uses separate workflow)

---

## 9. Key Files & References

| File | Description |
|------|-------------|
| `.sisyphus/plans/ops-cockpit.md` | Approved 30-task execution plan (Momus 47/50) |
| `iseller-dashboard/` | Reference codebase — DB patterns, component structure |
| `.openclaw/workspace/.env` | DB credentials, Vercel token, GitHub PAT |
| `.claude/skills/deploy-to-live/SKILL.md` | GitHub + Vercel deployment workflow |
| `.claude/skills/zuma-ff-skills/` | FF/FA/FS calculation logic + data pipeline |
| `.claude/skills/zuma-branch/` | Store network, branch/area structure, FF thresholds |
| `.claude/skills/zuma-sku-context/` | T1-T8 tier system, SKU naming conventions |
| `/Users/database-zuma/openclaw_ops_data_inventory.md` | Full DB schema inventory (84 tables) |
| `/Users/database-zuma/DIAGNOSTIC_RESULTS.md` | Planogram, item_transfer, STO, logistics deep-dive results |
| `Notion: OPS Dept HQ` | Full OPS org structure, OKRs, routine metrics |
| `Google Sheet: Dept Scorecard Q1 2026` | Per-person scorecard template (ID: 1maHrARXJdBjEhYsmtZbOoe0U879eYnT8) |
