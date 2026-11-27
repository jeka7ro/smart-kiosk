---
name: apple-design
description: >-
  Apple Human Interface Guidelines (HIG) UI/UX design & audit skill tailored for Smart Kiosk Admin and Kiosk screens (inspired by dickwu/apple-design-skill).
  Use whenever designing, refining, or auditing visual components, dark mode, modals, dashboards, charts, headers, buttons, or forms.
---

# Apple Design Skill — Smart Kiosk HIG

Use this skill when building or polishing UI in `packages/admin` or `packages/kiosk`. Always respect `.agents/AGENTS.md` and project preferences below.

## Project-Specific Overrides (Mandatory)
- **Typography:** Keep `'Plus Jakarta Sans'` everywhere. **Do NOT use `tabular-nums`** or `font-mono` / `<code>` for UI numbers or labels.
- **Branding:** Never alter the official GetApp PNG logo or brand logos (`<BrandLogo />`).
- **Dark Mode Surfaces (Neutral Black — NEVER bluish `slate`):**
  - Primary card surface: `dark:bg-[#1C1C1E]` or `dark:bg-[#161618]`
  - Inset / subtle surface: `dark:bg-white/[0.04]` (hover `dark:bg-white/[0.08]`)
  - Hairline border: `dark:border-white/[0.08]` (never `dark:border-slate-800` / `dark:bg-slate-900` / `dark:bg-slate-800` / `#0f172a`)
- **No Cheesy Placeholders:** Use clean neutral placeholders (e.g. `Introdu codul`, `Descriere`) — never hardcoded promo clichés (`VALENTIN10`, `flyer`, etc.).

## 5 Audit Lenses (Before Declaring Any UI Done)

### 1. Visual Craft & Hierarchy
- Every card has clear visual hierarchy: icon + title on Row 1, controls right-aligned, summary strip cleanly separated (no orphan badges wrapping beneath the title).
- Keep rounded concentric geometry (`rounded-full` for segmented pills/search/action buttons, `rounded-[12px]`–`rounded-[18px]` for cards/inputs/modals).
- Use semantic Apple accents: Blue (`#007AFF` / `#0A84FF`), Emerald (`#34C759` / `#10B981`), Amber (`#FF9500` / `#F59E0B`), Red (`#FF3B30`).

### 2. Platform Conventions & Consistency
- Reuse `.apple-card`, `.apple-segmented`, `.apple-segmented-item`, `.apple-glass-btn`, `.apple-btn-primary`, `.apple-btn-secondary`, `.apple-input` defined in `@layer components` of `packages/admin/src/index.css`.
- Icon + text buttons must stay single-line (`inline-flex items-center gap-1.5 whitespace-nowrap shrink-0`).
- Never mix raw `bg-slate-900` dark buttons into Apple HIG screens when `.apple-btn-primary` or `.apple-btn-secondary` belongs there.

### 3. Data Visualization Clarity (Charts & Dashboards)
- **Zero overlapping text:** Never allow axis labels (`01 no02 no03`), point badges (`50 c 51 cmd`), or legend items to collide.
- **Zero awkward truncation:** Numbers like averages (`med. 61 lei`), prices, and KPI values must have full horizontal breathing room — never cut off as `me...` or `S...`.
- **Dual-axis & comparative charts:** Always scale independent axes cleanly, format integer ticks cleanly (no `.00` clutter on axis ticks), and keep hover tooltips edge-aware so they never clip outside the card.

### 4. Interaction & Ergonomics
- Hover/selected states must respond smoothly across linked elements (e.g. donut slice ↔ list card ↔ bottom navigator bar).
- Interactive modals and popovers must support click-outside / `Esc` dismiss cleanly.

### 5. Writing & Microcopy
- Keep Romanian UI labels short, direct, diacritic-accurate (`Lună`, `Săpt.`, `Locații`, `Încasări`, `Comenzi`), and free of technical jargon or raw UUIDs (`9c63cff6-...`).
