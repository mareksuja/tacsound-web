# Tač saund – web

Verejná web verzia interaktívneho zvukového exponátu **Tač saund** (SteelPark Košice) na prezentovanie.

- `index.html` – úvodná stránka
- `hra/` – web export z Godotu 4.6.3 (preset „Web“, bez vlákien, šablóna `export/web/shell.html`)

Zdrojový projekt je v súkromnom repe `tac_saund`. Nový build: `export/web/exportuj_web.sh` (z `tač-saund/`),
potom obsah `builds/web/` skopírovať do `hra/` tu a pushnuť. Web verzia nemá telemetriu, ukážkový režim ani 90 s reset.
