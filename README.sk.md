# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 22. novembra 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Premeňte telefóny v triede na spoločnú obrazovku cez lokálny WebRTC — bez servera, s pluginmi-widgetmi.

Trade-free (bez obchodovania): bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľná: stránka projektora a päť aktivít (časovač, anketa, kvíz, lepiace poznámky, tabuľa) fungujú v jedinom `index.html`: otvorte ho na učiteľovom zariadení, pridajte telefóny cez QR alebo textový kód, bez servera a bez účtu. Aktivity bežia v izolovaných rámcoch. To, čo nebolo otestované (skutočné telefóny, iné prehliadače ako Chromium, skutočná sieť Wi-Fi), je uvedené nižšie a v `docs/compat.md`.

## Čo robí

- Dve roly v jednej stránke: na projektore (zobrazuje spoločnú obrazovku a riadi aktivity) a ako telefón (pripojí sa a zapája sa). Relácia pojme až 30 telefónov.
- Párovanie bez servera: každý telefón sa spáruje s projektorom výmenou kódu, ako QR snímky, fotografia kódu alebo vložený text; bez účtu, bez signalizačného servera, bez sledovania. Predvolene nič neopúšťa lokálnu sieť.
- Päť aktivít: odpočítavací časovač; anketa so živými stĺpcami a súborom CSV s výsledkom; kvíz (súbory otázok vo formáte JSON, čistý text alebo CSV, bonus za rýchlosť, tabuľa výsledkov, súbor CSV s bodmi, až päť sád uložených v zariadení), v ktorom správna odpoveď zostáva na projektore, kým sa neodhalí; lepiace poznámky z každého telefónu s textovým exportom; tabuľa s jednou farbou na telefón a exportom do PNG.
- Ovládanie učiteľa: zamknúť alebo odomknúť jeden telefón alebo všetky, odstrániť telefón, celá obrazovka, nechať obrazovku zapnutú, ukončiť reláciu. Telefón, ktorý vypadne a vráti sa, dostane späť svoje meno a farbu.
- Každé zariadenie má vlastný jazyk (osem) a vlastný vzhľad: svetlý alebo tmavý, vysoký kontrast, veľký text.
- API pre widgety a zdokumentovaný model oprávnení (`docs/widget-api.md`, `docs/sandbox.md`): nová aktivita je jeden deskriptor v `data/widgets/` plus jeden skript vo `widgets/`.
- Podpora klávesnice a čítačiek obrazovky, veľké dotykové plochy, rozloženie pre úzke obrazovky telefónov; bez sledovania, bez účtov, funguje offline.
- Inštalovateľná ako aplikácia a po prvej návšteve dostupná offline, ak sa poskytuje cez HTTPS (service worker uchováva stránku; nič iné sa neukladá ani neodosiela). Pri otvorení zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- `node scripts/build.mjs` zostaví jediný `index.html` zo `src/` (`engine.mjs` pre čistú logiku, `ui.js` pre rozhranie, `sandbox.js` pre kód bežiaci vnútri rámca, `i18n.mjs`, `app.css`, `sandbox.css`) a z `widgets/`; `--check` overí, že stránka zodpovedá zdrojom, vrátane haša každého widgetu.
- Projektor je autorita: telefón posiela požiadavky a projektor skontroluje verziu protokolu, mená, identifikátory widgetov, veľkosti správ, frekvencie a oprávnenia skôr, než niečo použije (`docs/protocol.md`). Hlasy, odpovede a body zostávajú na projektore.
- Každá aktivita beží v `<iframe sandbox="allow-scripts" srcdoc>`: bez origin, s politikou `default-src 'none'`, jedným súkromným kanálom správ a iba oprávneniami, ktoré uvádza jej deskriptor; samotná stránka nepovoľuje žiadne sieťové požiadavky (`docs/sandbox.md`).
- Telefóny a projektor komunikujú cez dátové kanály WebRTC, ktoré sa párujú ručne (QR snímky alebo vložený text); nič neprechádza cez server a pokiaľ nezadáte server STUN, žiadna požiadavka neopustí lokálnu sieť.
- `npm test` kontroluje jadro, limity protokolu, importér kvízu, widgety, preklady rozhrania aj widgetov, súbory PWA a dokumentáciu; prehliadačový test centra (`tests/proiector.test.mjs`) otvorí stránku v skutočných prehliadačoch Chromium so skutočnými spojeniami WebRTC, nepriateľským widgetom a nepriateľskými telefónmi. Vývoj vyžaduje Node.js 24 alebo novší; samotná stránka vyžaduje prehliadač s ES2017 a dátovými kanálmi WebRTC.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej sady (`pwa` v `src/app.json`); `--check` overuje aj tieto súbory a `npm test` kontroluje, že manifest, verzia service workera a CSP zodpovedajú stránke.

## Obmedzenia

- Alfa: žiadny skutočný telefón ani tablet a žiadny iný prehliadač než Chromium ju nespustili; všetko bolo testované v Chromiu so skutočnými spojeniami WebRTC na jednom stroji (`docs/compat.md`).
- Predvolene párovanie funguje iba v rovnakej lokálnej sieti. Server STUN, ktorý zadáte, ho môže umožniť aj medzi sieťami (tu nevyskúšané), ale neexistuje relé (TURN), takže ho môže blokovať hosťovská sieť Wi-Fi izolujúca zariadenia, VPN a mnohé školské, firemné a mobilné siete. Každý telefón potrebuje vlastnú výmenu kódov, takže pridanie celej triedy trvá niekoľko minút.
- Párovanie ukazuje IP adresu každého zariadenia druhému (dialóg sa najprv opýta). Kanál je šifrovaný, ale totožnosť druhého zariadenia sa neoveruje: párujte iba vo vlastnej miestnosti.
- Sandbox nezabráni nepriateľskej aktivite, aby zmrazila vlastný rámec (v niektorých prehliadačoch celú kartu), a aktivita môže využívať svoj súkromný kanál až do jeho limitov. Pridávajte iba aktivity, ktorých zdrojový kód ste čítali (`docs/sandbox.md`).
- Kvíz číta súbory JSON, čistý text a CSV. Formát „Undava“ požadovaný v prvom pláne sa nenašiel zdokumentovaný nikde a nebol testovaný so skutočnými súbormi Undava (`docs/quiz-format.md`).
- Medzi reláciami si zariadenie ponecháva iba vlastné nastavenia (meno, vysoký kontrast, veľký text) a sady kvízu, ktoré sa rozhodnete uložiť; výsledky, poznámky a kresby sa neukladajú, ak ich nestiahnete. Projektor, ktorý znova načíta stránku, ukončí reláciu a telefóny sa musia spárovať znova.
- Relácia pojme až 30 telefónov, čo vynucuje jadro; prehliadačové testy použili najviac tri skutočné spojenia.
- Rozhranie a aktivity existujú v ôsmich jazykoch; verzie vo francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine boli preložené softvérom a nekontrolovali ich rodení hovoriaci.

## Zapojte sa za 5 minút

1. Vytvorte fork tohto repozitára.
2. Skopírujte `data/widgets/example.json` do `data/widgets/<id>.json` a upravte ho (schéma v `schema.json`), potom spustite `python scripts/validate.py`.
3. Napíšte `widgets/<id>/index.js` (pozri `docs/widget-api.md`): `export function mount(container, api)` a `strings` vo všetkých ôsmich jazykoch.
4. Otestujte čisté funkcie v `test/widgets.test.mjs`, potom spustite `npm test` a `node scripts/build.mjs`.
5. Otvorte pull request s novo vygenerovaným `index.html`.

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Prispievané údaje: uveďte ich zdroj; vydávajú sa pod rovnakou licenciou, pokiaľ súbor neuvádza inak.

## Podpora

Ak je tento projekt užitočný, môžete mi [kúpiť kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa napísaním `@all-contributors please add @you for data` do svojho pull requestu.
