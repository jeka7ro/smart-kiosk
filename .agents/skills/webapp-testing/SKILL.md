---
name: webapp-testing
description: >-
  Structured frontend & visual verification protocol for Smart Kiosk Admin and Kiosk apps (inspired by anthropics/skills webapp-testing).
  Use after non-trivial UI, chart, modal, or responsive layout changes to verify builds, AST safety, multi-viewport layout integrity, and live API contracts before reporting completion.
---

# Webapp Testing & Multi-Viewport Verification (Smart Kiosk)

Use this skill after UI, dashboard, chart, modal, or responsive layout changes in `packages/admin` or `packages/kiosk`.

## 1. Static & Build Verification (Mandatory After Every UI Edit)
1. **Production build:**
   - Admin: `npm --prefix packages/admin run build`
   - Kiosk (if touched): `npm --prefix packages/kiosk run build`
2. **AST Undefined-Identifier Scan:**
   - Parse every modified `.jsx`/`.js` file via Vite `transformWithEsbuild` + Rollup `parseAst` to verify **0 undefined runtime variables** (prevents `ReferenceError` white screens in React renders that Vite's bundler does not catch at build time).
3. **CSS Output Check (when modifying layout/breakpoints/themes):**
   - Verify expected classes and media queries (`@media (min-width: ...)`) are present in the built CSS artifact and check for unintended legacy classes (e.g., `dark:bg-slate-900` inside neutral-dark components).

## 2. Multi-Viewport Layout Checklist
Verify (mentally against exact pixel budgets AND via real headless browser measurement when available) across the 4 Smart Kiosk display tiers:
- **Mobile / QR Portal (`375px` / `390px`):** `document.documentElement.scrollWidth <= window.innerWidth` (0 horizontal overflow), inputs `>= 16px`, buttons `>= 44px`, no clipped popovers.
- **Laptop (`1280px` / `1440px`):** Single-row headers/toolbars without awkward orphan pills; brand cards show full values (`cmd` + `med. X lei`) with zero `me...` truncation.
- **21:9 Ultrawide / 27" 5K HiDPI (`2100px–2999px`):** 3-column Row 1 bento layout, no overly stretched SVG charts or empty side gutters.
- **32:9 Super-Ultrawide / 5K Dual-QHD (`3000px–5120px`):** Full 100% width utilization, 4 charts on Row 1 + Top Products & Orders on Row 2, optical font scaling legible.

## 3. Chart & Interactive Element Geometry Checks
When editing `DashboardCharts3D.jsx` or any SVG visualization:
- Confirm X-axis label width `< slotW` for maximum slot count (up to 31 days in a month).
- Confirm dual Y-axis ticks are clean round numbers with zero overlap against first/last data point labels.
- Confirm hover tooltips flip edge-aware (`left` vs `right`) so they never clip at card edges.
- Confirm real backend endpoints (`/api/orders?startDate=...&endDate=...`) actually return data for comparative periods (`Azi vs Ieri`, `Ieri vs Alaltăieri`, `Lună vs Luna trec.`).

## 4. Browser Automation Note
If Chrome DevTools MCP or Playwright is available without sandbox `EPERM`, inspect live DOM geometry (`getBoundingClientRect()`, `scrollWidth > clientWidth`, console errors). If browser launch is blocked by OS sandbox, report the block honestly and rely on production build + Rollup AST + live API contract checks — never bypass sandbox restrictions.
