---
trigger: always_on
---
# Verification Gate & Debugging Discipline (Smart Kiosk)

> Inspirat din `obra/superpowers` (`verification-before-completion` + `systematic-debugging`). Se aplică tuturor modificărilor din Smart Kiosk.

## 1. Zero afirmații „gata / rezolvat” fără dovadă proaspătă
Înainte să raportezi că o modificare este gata, rulează verificarea **DUPĂ ultima editare**:
- **Admin (`packages/admin`):** `npm --prefix packages/admin run build` + verificare AST pentru identificatori nedefiniți (previne `ReferenceError` / ecran alb) pe fișierele JSX modificate.
- **Kiosk (`packages/kiosk`):** `npm --prefix packages/kiosk run build`.
- **Backend (`packages/backend`):** `node -c` pe fiecare fișier `.js` modificat + verificare că payload-ul API trimis de frontend corespunde 1:1 cu ce citește ruta și serviciul backend + schema DB.
- **Comparații / rapoarte cu date:** verifică că sursa de date chiar încarcă intervalul cerut din `/api/orders` (nu `0.00` din lipsă de fetch și nu date mock).

## 2. Regula celor 3 încercări (3-Fix Limit)
- Dacă 2–3 fix-uri consecutive pe același simptom eșuează, **OPREȘTE-TE** din cârpeli.
- Revizuiește cauza rădăcină (fluxul real de date, specificitatea CSS, fișiere suprascrise de editor, timezone/DST) și explică cauza înainte de următoarea editare.

## 3. Audit obligatoriu înainte de orice `git push`
Nu executa `git push` fără acordul explicit al utilizatorului. Înainte de commit/push verifică obligatoriu:
1. `git diff packages/pos-bridge packages/backend/src/services/verifoneSerialService.js packages/backend/src/services/raiffeisenEcrService.js` este gol (cu excepția cazului în care s-a cerut expres o modificare POS).
2. Nu sunt incluse fișiere auto-generate local (`packages/backend/data/product_translations.json`, `.agents/TODO.md`, fișiere temporare).
3. Contractul frontend ↔ backend ↔ DB este 100% aliniat pe fiecare feature nou.
