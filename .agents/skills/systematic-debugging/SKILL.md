---
name: systematic-debugging
description: >-
  4-phase root-cause debugging methodology and pre-push code review checklist for Smart Kiosk (inspired by obra/superpowers systematic-debugging and mattpocock/skills diagnosing-bugs & code-review).
  Use when diagnosing bugs, white screens, missing data, desynced states, build failures, or performing a pre-push safety audit.
---

# Systematic Debugging & Pre-Push Review (Smart Kiosk)

## Part A — 4-Phase Root-Cause Debugging (Zero Guessing)

### Phase 1: Reproduce & Gather Evidence
- Read the exact error stack trace, console log, network response, or screenshot first.
- Check `git status --short` and `git diff` early — on this machine, open editor tabs can occasionally overwrite files on disk with stale buffers.

### Phase 2: Trace the Full Data Flow (Frontend ↔ API ↔ Service ↔ DB)
- Never patch only the symptom in UI without verifying the upstream data source:
  - Missing chart numbers (`0.00 lei`)? Check what `App.jsx` actually fetches from `/api/orders`, not just the chart renderer.
  - Missing saved fields (e.g. `brandIds`)? Trace all 4 layers: Admin form payload → Express route (`req.body`/`req.query`) → Service SQL (`INSERT`/`UPDATE`/`rowTo*`) → DB column (`db/index.js`).
  - Resetting timers / flickering UI? Inspect parent re-renders and unstable array/object references passed as props.

### Phase 3: Apply Minimal Surgical Fix & Respect the 3-Fix Limit
- Fix the true root cause with the smallest targeted diff.
- **3-Fix Limit:** If 3 attempted fixes fail to resolve the issue, **STOP**, report what was ruled out, and re-evaluate the underlying design before trying again.

### Phase 4: Verify Empirically
- Re-run build + syntax/AST check + targeted unit or live read-only API check proving the bug is gone and no regression was introduced.

---

## Part B — Smart Kiosk Pre-Push Code Review Checklist

Run before confirming any `git push` (never push without explicit user permission):
1. **POS Protocol Safety:** Confirm `packages/pos-bridge/`, `verifoneSerialService.js`, and `raiffeisenEcrService.js` have `0` unintended edits (and strictly obey `.agents/rules/pos_rules.md` if touched).
2. **Remote Sync:** Check `git ls-remote origin refs/heads/main` vs local `HEAD` so no remote commits (e.g., Paperclip) are missed.
3. **Exclude Local Noise:** Never commit auto-generated local files (`packages/backend/data/product_translations.json`, local `data/*.json`, `.agents/TODO.md`).
4. **Full Contract Parity:** Every new field or query param matches across Admin, Kiosk, Backend route, Backend service, and PostgreSQL schema (`IF NOT EXISTS` migrations).
5. **Opt-In / Fail-Closed Defaults:** Kiosk customer-facing features (vouchers, promos) fail closed (`false` / hidden) when not explicitly enabled in Admin.
6. **Build & AST Clean:** `node -c` on modified backend JS, `vite build` on Admin & Kiosk, and Rollup AST undefined-identifier scan = 0 new warnings.
7. **Changelog Updated:** New entry prepended at the top of `.agents/CHANGELOG.md`.
