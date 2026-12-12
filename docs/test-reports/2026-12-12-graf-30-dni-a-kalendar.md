# Test report: graf „Posledních 30 dní“ a rámeček dnešku v kalendáři

- **Datum:** 2026-12-12
- **Větev:** `feature/profile-chart-detail` (z `origin/main`, commit `c08851e`)
- **Testováno:** profil uživatele (`/u/<uživatel>`)
- **Prostředí:** lokální demo (`docker-compose.demo.yml`, `seed_demo --reset`), účty `tomas`, `petr`, `jana`, `martin`, `eva`, `lukas` (heslo `demo`)
- **Zařízení:** Samsung SM-A566B (Chrome, 1080×2340) přes `adb reverse`; desktopový Chrome s šířkou 360 px

## Změny

1. **Graf „Posledních 30 dní“:** osa y (`0` a cíl), řádek s detailem vybraného dne (`so 28. 11. · 60 / 50 · splněno`), výběr dne klepnutím nebo tažením, tlačítka `‹` `›`, svislý pruh u vybraného dne a trvalá nápověda pod grafem. Na sloupcích nejsou žádné popisky.
2. **Kalendář:** rámeček dnešního dne už není na Androidu ořezaný (`.heat-grid` dostal odsazení kompenzované záporným okrajem).

Tahle verze grafu nahradila první návrh (svisle otočená čísla nad každým sloupcem), který se uživateli graficky nelíbil. Výsledky první verze zde nejsou, platí jen pro finální stav.

## Výsledky

| # | Scénář | Výsledek | Důkaz |
|---|---|---|---|
| 1 | Data v grafu odpovídají databázi (30 sloupců × 7 účtů) | PASS | Hodnoty všech sloupců v HTML se shodují s `SUM(count)` z DB. |
| 2 | Po otevření je vybraný dnešek a vidět je svislý pruh | PASS | Screenshot z telefonu: `dnes · 0 / 50 · nic`, pruh je vidět i pro den bez sloupce. |
| 3 | Nápověda pod grafem | PASS | Screenshot z telefonu: „Klepni nebo táhni prstem po grafu pro detail dne“. |
| 4 | Tažení prstem vybere den | PASS | Telefon: `so 28. 11. · 60 / 50 · splněno`, v DB 60. |
| 5 | Klepnutí vybere sloupec pod prstem | PASS | Telefon: klepnutí vybralo `st 18. 11. · 64 / 50`, v DB 64. |
| 6 | Tlačítko `‹` posune o den zpět | PASS | Telefon: z 28. 11. na 27. 11. (`59 / 50`, v DB 59). |
| 7 | Svislý posun stránky přes graf funguje a nemění výběr | PASS | Telefon: stránka se posunula a výběr zůstal. Původní verzi s výběrem při `pointerdown` jsem kvůli tomu opravil. |
| 8 | Krajní dny a tlačítka | PASS | Prohlížeč: první den `pá 13. 11. · 118 / 50` s vypnutým `‹`, poslední `dnes` s vypnutým `›`. Zrušený dotyk výběr nezměnil. |
| 9 | Hodnoty detailu v prohlížeči | PASS | 13. 11. = 118, 18. 11. = 64, 3. 12. = 88, 9. 12. = 105, shodně s DB. |
| 10 | Rámeček dnešku v kalendáři na Androidu | PASS | Screenshot z telefonu: rámeček je celý vidět ze všech 4 stran (`petr`, `lukas`). |
| 11 | Dnešek v posledním řádku kalendáře (neděle) | PASS, jen simulace | Dnes je sobota. Přidal jsem buňku s `today` do pravého dolního rohu. Rezerva rámečku je 0,5 px a je na screenshotu celý. Skutečnou neděli to nenahrazuje. |
| 12 | Rozložení kalendáře beze změny | PASS | Popisky po/st/pá/ne zůstaly zarovnané s řádky 1, 3, 5, 7. Srovnání se starým stavem přes `git stash` se nedělalo. |
| 13 | Regrese | PASS | `/`, `/prehled`, `/nastaveni`, profily `petr`, `jana`, `lukas`, `/api/dnes`, `style.css`, `app.js` vrací 200. V konzoli nejsou žádné zprávy. |
| 14 | Ruční vyzkoušení uživatelem na vlastním telefonu | PASS | Uživatel potvrdil, že vše funguje. |

## Neověřeno

- **Uživatel s méně než 30 dny dat:** netestováno. Ověřen byl jen účet bez dat (`admin`, osa `0` a cíl, žádná chyba).
- **Skutečná neděle v kalendáři:** jen simulace (položka 11).
- **Tmavý režim:** aplikace ho nemá (v CSS není `prefers-color-scheme`).
- **Neobjasněná jednorázová anomálie:** u první verze detailu se po klepnutí na `‹` jednou zobrazilo `včera` místo `27. 11.`. Při dalším klepnutí na `‹` na telefonu (už s opraveným výběrem) i v programovém testu v prohlížeči (3× `‹`, 1× `›`) se to nezopakovalo. Příčinu neznám.

## Pozorování mimo rozsah změny

- `/u/admin` vrací pro běžného uživatele 404. Je to záměr (`main.py`: neaktivní uživatele vidí jen admin).
