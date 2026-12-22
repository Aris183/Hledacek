# Hledáček

Soukromá pomůcka do telefonu: seznam věcí, které hledáš na Vintedu. Tlačítko **Hledat** otevře Vinted s vyplněným hledáním.

Hledáček nabídky sám **nehlídá** a stránky Vintedu nečte. S Vintedem není nijak spojený.

## Zapnutí (GitHub Pages)

Stačí to udělat jednou, v prohlížeči v telefonu:

1. Otevři https://github.com/Aris183/Hledacek a přihlas se.
2. Klepni na **Settings** (Nastavení). Když ho nevidíš, je pod třemi tečkami **…**
3. Pokud máš účet zdarma, repozitář musí být veřejný: úplně dole v části **Danger Zone** klepni na **Change visibility** → **Change to public** a potvrď. Uvidí se kód a zadání, tvůj seznam ne.
4. V nastavení otevři **Pages**.
5. U **Source** vyber **Deploy from a branch**.
6. U **Branch** vyber **main** a složku **/ (root)**, potom **Save**.
7. Počkej pár minut a otevři https://aris183.github.io/Hledacek/

## Přidání na plochu (Android, Chrome)

1. Otevři adresu Hledáčku v Chromu.
2. Klepni na tři tečky vpravo nahoře.
3. Vyber **Přidat na plochu** a potvrď.

Bez internetu se stránka nemusí otevřít.

## Používání

- **+ Přidat věc**: povinný je jen název.
- **Hledat**: otevře Vinted a zapíše čas hledání.
- **Nalezeno**: přesune věc dolů mezi nalezené. Tlačítkem **Vrátit** ji dáš zpět.
- **Velikost** a **Nevhodná slova** jsou jen připomínky na kartě, Vinted podle nich nefiltruje.

## Záloha

Seznam i fotky jsou uložené jen v prohlížeči tvého telefonu. **Smazáním dat prohlížeče o ně přijdeš.**

- **Uložit zálohu**: stáhne soubor `hledacek-zaloha-….json` do Stažených souborů. Ulož si ho třeba na Disk.
- **Obnovit ze zálohy**: vyber soubor, zkontroluj počet věcí a potvrď. Současný seznam se **celý přepíše**.

Stejným způsobem seznam přeneseš do jiného telefonu nebo prohlížeče.

## Kontrola filtrů na Vintedu

Názvy filtrů v odkazu Vinted oficiálně nepopisuje, proto je ověř v telefonu:

1. Přidej zkušební věc s cenou od i do a jedním stavem.
2. Klepni na **Hledat**.
3. Na Vintedu zkontroluj text, cenu, řazení od nejnovějších a stav.
4. Zopakuj pro každý z pěti stavů.

Když se místo prohlížeče otevře aplikace Vinted a filtry chybí, dej o tom vědět.

## Soubory

- `index.html`: celá aplikace
- `README.md`: tento návod
- `CLAUDE.md`: zadání projektu pro Claude Code
