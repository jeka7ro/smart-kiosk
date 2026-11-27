---
name: web-ui-guidelines
description: >-
  Curated web interface & React engineering guidelines for Smart Kiosk (filtered from vercel-labs/agent-skills web-design-guidelines & react-best-practices, adapted for Vite + React without Next.js RSC or tabular-nums).
  Use when building responsive layouts, multi-language Kiosk screens, forms, modals, touch targets, or React state/fetching logic.
---

# Web UI & React Guidelines (Smart Kiosk)

Adapted from `vercel-labs/agent-skills` for our **Vite + React + Tailwind v4** Admin & Kiosk apps.
*(Project override: Do NOT apply `tabular-nums` or Next.js RSC patterns.)*

## 1. Anti-Overflow & Multi-Language Layout Safety
- **Always add `min-w-0`** on flex/grid children that contain text, labels, or truncated titles so long strings (especially across 7 Kiosk languages or narrow cards) never blow out container widths or cause horizontal scroll.
- **Never hardcode narrow pixel widths** around text badges (`width="34"` for `"148 cmd"`): compute widths dynamically or use flex/padding.
- **Responsive ultrawide safety:** For complex multi-breakpoint dashboard grids (Laptop `1280px` → 21:9 `2100px` → 5K 32:9 `3000px+`), prefer explicit CSS Grid classes in `index.css` over competing Tailwind arbitrary breakpoints (`min-[2600px]:col-span-*` vs `xl:col-span-*`) and mount each widget once.

## 2. Touch, Kiosk & iOS Safari Hygiene
- **Touch targets:** All interactive buttons on Kiosk and mobile Admin must meet `>= 44×44px` effective tap target size.
- **Prevent double-tap zoom lag:** Use `touch-action: manipulation` on interactive controls.
- **Prevent iOS input auto-zoom:** Keep `<input>`, `<select>`, and `<textarea>` font-size `>= 16px` on touch/mobile contexts (or deliberate desktop-only compact inputs).
- **Modal scroll containment:** Apply `overscroll-behavior: contain` on scrollable modal bodies so background pages do not bounce/scroll behind modals.
- **Explicit image sizing:** Always size images cleanly (`object-contain` / `object-cover`) inside explicit containers to avoid layout shifts (CLS).

## 3. Accessibility & Focus
- Use semantic `<button type="button">` for actions (avoid `<div onClick>` unless wrapping nested controls, and stop propagation explicitly when nested).
- Provide `title` / `aria-label` on icon-only buttons (Refresh, Dark Mode, Fullscreen, Close `×`).
- Respect keyboard dismissal (`Esc`) and visible focus states.

## 4. React Performance & State Stability (Vite + React)
- **Eliminate request waterfalls:** Fetch independent endpoints in parallel via `Promise.all` (e.g., current period orders + comparison period orders, live status + bridge status).
- **Keep state references stable:** Never return a newly allocated array (`prev => prev.filter(...)` when nothing changed) on high-frequency Socket.IO / polling events — unstable references re-trigger downstream `useEffect` timers (e.g., resetting toast auto-dismiss timers).
- **Key timers on primitives:** Drive `setTimeout` / auto-dismiss effects off primitive IDs (`activeId`, `activeKind`, `durationMs`) and refs for callbacks rather than object/array references.
- **Clean up async effects:** Always guard `fetch` promises inside `useEffect` with an `isCancelled` flag or `AbortController` so rapid period/tab switching never overwrites fresh state with stale responses.
- **Rules of Hooks:** Declare all `useState`, `useEffect`, `useMemo`, `useCallback`, `useRef` unconditionally **above** any early `return` (such as `if (!token) return <LoginScreen />;`).
- **DST-safe date math:** Compute calendar day differences with `Date.UTC(y, m, d)` instead of local timestamp subtraction `/ 86400000` to avoid off-by-one bugs on March/October DST transitions.
