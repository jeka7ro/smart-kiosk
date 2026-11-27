---
trigger: always_on
---
# Karpathy Engineering Guidelines (Smart Kiosk)

> Prioritate: `.agents/AGENTS.md` și `.agents/rules/pos_rules.md` au întotdeauna prioritate absolută peste acest ghid.

## 1. Think Before Coding
- Nu presupune cerințe ambigue și nu ascunde incertitudinile.
- Dacă o cerință are două interpretări sau un risc tehnic (ex. POS, date live, API lipsă pe Render), spune explicit înainte să scrii cod.
- Dacă există o soluție mai simplă și mai sigură decât ce pare evident la prima vedere, propune-o.

## 2. Simplicity First
- Scrie minimul de cod care rezolvă exact cerința — fără abstracții speculative, opțiuni necerute sau funcționalități inventate.
- Nu adăuga librării sau dependențe noi când CSS nativ / cod existent rezolvă curat problema.

## 3. Surgical Changes
- Modifică **strict** liniile legate direct de cererea utilizatorului.
- Fără „drive-by refactoring”: nu reformata, nu redenumi și nu rescrie cod funcțional adiacent (mai ales în fișiere mari ca `App.jsx`, `DashboardCharts3D.jsx`, `orders.js`, `iikoService.js`).
- Curăță strict importurile / variabilele nefolosite introduse de propria ta modificare; nu șterge cod sau date pre-existente fără cerere expresă.

## 4. Goal-Driven Execution
- Transformă orice cerere într-un criteriu verificabil (build curat, 0 erori AST, răspuns API real, zero coliziuni vizuale).
- Nu presupune că o modificare funcționează — verifică concret înainte de a răspunde.
