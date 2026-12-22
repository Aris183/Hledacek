# Hledáček pro Vinted: zadání projektu

Tento soubor čti na začátku každé práce na projektu.

## S kým pracuješ

- Uživatel píše česky, neumí programovat a používá jen telefon nebo tablet s Androidem.
- Odpovídej česky a jednoduše. Návody piš krok za krokem pro mobil, bez terminálu a bez počítače.
- Větší změnu nejdřív popiš a počkej na schválení. U důležitých rozhodnutí nabídni varianty a jednu doporuč.
- Po každé větší změně napiš: co se změnilo, proč, které soubory jsou nové a upravené, jak to pomůže dalšímu vývoji a jak si to uživatel ověří.
- Vždy odděl, co jsi skutečně otestoval a co jsi jen zkontroloval v kódu.
- Zachovej funkční části. Chybu v existujícím kódu nejdřív popiš, potom oprav.

## Co stavíme

Mobilní webovou stránku se seznamem věcí, které uživatel hledá na Vintedu. U každé věci je tlačítko „Hledat“, které otevře Vinted s vyplněným hledáním. Nabídky si uživatel prohlíží sám.

## Hranice projektu

Podmínky Vintedu (článek 6, znění od 8. 10. 2026) bez jeho souhlasu zakazují boty, scraping a crawling. Proto program:

- nestahuje ani nečte stránky nebo API Vintedu, ani anonymně, přes proxy nebo přes GitHub Actions
- nepřihlašuje se, nenakupuje a nikomu nepíše
- pouze sestaví odkaz, který uživatel sám otevře klepnutím

Automatické hlídání nepřidávej, dokud uživatel nedoloží souhlas Vintedu nebo oficiální způsob přístupu. V aplikaci netvrď, že sama hlídá nové nabídky.

## Technické řešení

- Čisté HTML, CSS a JavaScript v jednom souboru `index.html`. Bez frameworku, sestavování, serveru a externích knihoven.
- Hostování: GitHub Pages z větve `main`, kořenová složka.
- Data jen v telefonu: IndexedDB, protože se ukládají i fotky. Nic se neposílá na GitHub ani jinam.
- Soubory první verze: `index.html`, `README.md` a tento `CLAUDE.md`.

## První verze

### Údaje o předmětu

| Pole | Povinné | Použití |
|---|---|---|
| Název | ano | nadpis karty |
| Hledaný výraz | ne | text hledání; když chybí, použije se název |
| Značka | ne | přidá se k textu hledání, pokud v něm ještě není |
| Velikost | ne | jen poznámka na kartě |
| Cena od, cena do (Kč) | ne | filtr v odkazu |
| Přijatelné stavy | ne | filtr v odkazu, lze vybrat více |
| Nevhodná slova | ne | jen připomínka na kartě, výsledky netřídí |
| Fotka | ne | náhled; před uložením zmenšit na nejvýše 1000 px |
| Poznámka | ne | volný text |

### Funkce

1. Přidat, upravit a smazat předmět. Smazání potvrdit přímo ve stránce.
2. Tlačítko „Hledat“ otevře Vinted a uloží čas posledního otevření.
3. Karta ukazuje fotku, název, cenu, stavy, nevhodná slova a kdy se naposledy hledalo.
4. Věc lze označit jako nalezenou. Přesune se do samostatné části a lze ji vrátit.
5. Záloha celého seznamu včetně fotek do souboru JSON a obnovení z něj. Před obnovením ukázat počet předmětů a nechat potvrdit přepsání.
6. Srozumitelný prázdný stav a české chybové hlášky, i když se nepovede uložení.

### Odkaz na Vinted

Základ: `https://www.vinted.cz/catalog`

Předpokládané parametry:

- `search_text`: text hledání
- `price_from`, `price_to`, `currency=CZK`: cena
- `order=newest_first`: od nejnovějších
- `status_ids[]`: stav, pro každý vybraný stav jednou
  - `6` nové s visačkou
  - `1` nové bez visačky
  - `2` velmi dobré
  - `3` dobré
  - `4` uspokojivé

Názvy parametrů a čísla stavů nejsou oficiálně zdokumentované a nejsou ověřené. Drž je pohromadě na jednom místě v kódu. Neověřuj je stahováním Vintedu: požádej uživatele, aby klepl na „Hledat“ a potvrdil, zda sedí text, cena, řazení a každý stav.

Odkaz skládej přes `URL` a `URLSearchParams`. Prázdná pole vynech.

### Vzhled a bezpečnost

- Nejdřív pro šířku 360 px, tlačítka vysoká aspoň 48 px, čitelné ve světlém i tmavém režimu.
- Vlastní jednoduchý vzhled. Nepoužívej logo Vintedu a do patičky napiš, že jde o soukromou pomůcku nespojenou s Vintedem.
- Uživatelský text vkládej přes `textContent`, ne `innerHTML`. Soubor se zálohou před obnovením zkontroluj.

## Kdy je první verze hotová

- [ ] Předmět s fotkou zůstane po zavření a otevření stránky.
- [ ] Úprava, smazání a označení jako nalezené fungují.
- [ ] Odkaz je správný i s češtinou, znakem `&` a prázdnými poli.
- [ ] Cena od vyšší než cena do ukáže chybu.
- [ ] Záloha se po smazání dat obnoví včetně fotek; poškozený soubor data nezmění.
- [ ] Na šířce 360 px nic nepřetéká.
- [ ] Uživatel na telefonu potvrdil, že filtry na Vintedu sedí.
- [ ] `README.md` česky popisuje zapnutí GitHub Pages, přidání na plochu a zálohování.

## Postup práce

1. Krátce shrň, jak zadání chápeš, a počkej na schválení.
2. Vytvoř první verzi a otestuj, co jde bez přístupu na Vinted.
3. Předej změny jako pull request a popiš, jak ho v telefonu sloučit.
4. Proveď uživatele zapnutím GitHub Pages a kontrolou na telefonu.
5. Další funkce přidávej po jedné.

## Nápady na později

Dělej je jen po schválení: řazení a štítky, kopírování předmětu, fungování bez internetu.
