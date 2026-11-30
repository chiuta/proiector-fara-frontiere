# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 22. 11. 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Změňte telefony ve třídě ve společnou obrazovku přes místní WebRTC – bez serveru, s doplňkovými widgety.

Bez obchodování: žádné sledování, žádné reklamy, žádné účty, funguje offline.

## Stav

Alfa, použitelná: stránka projektoru a pět aktivit (časovač, anketa, kvíz, lepicí lístky, tabule) fungují v jediném souboru `index.html`: otevřete jej na učitelově zařízení, přidejte telefony pomocí QR nebo textového kódu, bez serveru a bez účtu. Aktivity běží v izolovaných rámcích. Co nebylo vyzkoušeno (skutečné telefony, jiné prohlížeče než Chromium, skutečná Wi-Fi), je uvedeno níže a v `docs/compat.md`.

## Co umí

- Dvě role v jedné stránce: u projektoru (zobrazuje sdílenou obrazovku a řídí aktivity) a jako telefon (připojí se a účastní se). Jedna relace pojme až 30 telefonů.
- Párování bez serveru: každý telefon se s projektorem spáruje výměnou kódu, ve formě QR snímků, fotografie kódu nebo vloženého textu; žádný účet, žádný signalizační server, žádné sledování. Ve výchozím nastavení nic neopouští místní síť.
- Pět aktivit: odpočítávací časovač; anketa s živými sloupci a CSV s výsledkem; kvíz (soubory s otázkami ve formátu JSON, prostý text nebo CSV, bonus za rychlost, žebříček, CSV s body, až pět sad uložených v zařízení), v němž správná odpověď zůstává na projektoru skrytá, dokud není odhalena; lepicí lístky ze všech telefonů s textovým exportem; tabule s jednou barvou pro každý telefon a exportem do PNG.
- Ovládání pro učitele: zamknout nebo odemknout jeden telefon či všechny, odebrat telefon, celá obrazovka, nechat obrazovku rozsvícenou, ukončit relaci. Telefon, který vypadne a znovu se připojí, dostane zpět své jméno a barvu.
- Každé zařízení má svůj vlastní jazyk (osm) a svůj vlastní vzhled: světlý nebo tmavý, vysoký kontrast, velký text.
- Rozhraní API pro widgety a zdokumentovaný model oprávnění (`docs/widget-api.md`, `docs/sandbox.md`): nová aktivita je jeden popisovač v `data/widgets/` a jeden skript ve `widgets/`.
- Podpora klávesnice a čtečky obrazovky, velké dotykové plochy, rozvržení pro úzké obrazovky telefonů; žádné sledování, žádné účty, funguje offline.
- Lze nainstalovat jako aplikaci a po první návštěvě je dostupná offline, pokud je poskytována přes HTTPS (service worker uchovává stránku; nic dalšího se neukládá ani neodesílá). Při otevření ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- `node scripts/build.mjs` sestaví jediný `index.html` ze `src/` (`engine.mjs` pro čistou logiku, `ui.js` pro rozhraní, `sandbox.js` pro kód běžící uvnitř rámce, `i18n.mjs`, `app.css`, `sandbox.css`) a ze `widgets/`; `--check` ověří, že stránka odpovídá zdrojům, včetně hashe každého widgetu.
- Projektor je autorita: telefon posílá požadavky a projektor před jejich použitím zkontroluje verzi protokolu, jména, identifikátory widgetů, velikosti zpráv, četnosti a oprávnění (`docs/protocol.md`). Hlasy, odpovědi a body zůstávají na projektoru.
- Každá aktivita běží v `<iframe sandbox="allow-scripts" srcdoc>`: bez původu (origin), s politikou `default-src 'none'`, jedním soukromým komunikačním kanálem a pouze s oprávněními, která uvádí její popisovač; samotná stránka nepovoluje žádný síťový požadavek (`docs/sandbox.md`).
- Telefony a projektor komunikují přes datové kanály WebRTC, které se párují ručně (QR snímky nebo vložený text); nic neprochází serverem a pokud nezadáte server STUN, žádný požadavek neopustí místní síť.
- `npm test` kontroluje engine, limity protokolu, importér kvízů, widgety, překlady rozhraní i widgetů, soubory PWA a dokumentaci; prohlížečový test hubu (`tests/proiector.test.mjs`) otevírá stránku ve skutečných prohlížečích Chromium se skutečnými spojeními WebRTC, nepřátelským widgetem a nepřátelskými telefony. Vývoj vyžaduje Node.js 24 nebo novější; samotná stránka vyžaduje prohlížeč s ES2017 a datovými kanály WebRTC.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` pomocí sdílené sady (`pwa` v `src/app.json`); `--check` je rovněž ověřuje a `npm test` kontroluje, že manifest, verze service workeru a CSP odpovídají stránce.

## Omezení

- Alfa: nespustil ji žádný skutečný telefon ani tablet a žádný jiný prohlížeč než Chromium; vše bylo vyzkoušeno v Chromiu se skutečnými spojeními WebRTC na jednom počítači (`docs/compat.md`).
- Ve výchozím nastavení párování funguje jen ve stejné místní síti. Vámi zadaný server STUN může umožnit párování i mezi sítěmi (zde nevyzkoušeno), ale není k dispozici žádné relé (TURN), takže ho mohou stále blokovat hostovské Wi-Fi, které izoluje zařízení, sítě VPN a mnoho školních, firemních a mobilních sítí. Každý telefon potřebuje vlastní výměnu kódů, takže přidání celé třídy zabere několik minut.
- Při párování každé zařízení vidí IP adresu druhého (dialog se předtím zeptá). Kanál je šifrovaný, ale totožnost druhého zařízení se neověřuje: párujte jen ve vlastní místnosti.
- Sandbox nezabrání nepřátelské aktivitě, aby zamrazila vlastní rámec (v některých prohlížečích celou kartu), a aktivita může svůj soukromý kanál využívat až do jeho limitů. Přidávejte jen aktivity, jejichž zdrojový kód jste si přečetli (`docs/sandbox.md`).
- Kvíz čte soubory JSON, prostého textu a CSV. Formát „Undava“ požadovaný v prvním plánu nebyl nikde zdokumentován a nebyl vyzkoušen se skutečnými soubory Undava (`docs/quiz-format.md`).
- Mezi relacemi si zařízení uchovává jen vlastní nastavení (jméno, vysoký kontrast, velký text) a sady kvízů, které se rozhodnete uložit; výsledky, lístky a kresby se neukládají, pokud si je nestáhnete. Projektor, který stránku znovu načte, ukončí relaci a telefony se musí spárovat znovu.
- Jedna relace pojme až 30 telefonů, což engine vynucuje; prohlížečové testy používaly nejvýše tři skutečná spojení.
- Rozhraní a aktivity existují v osmi jazycích; francouzská, italská, španělská, portugalská, německá a maďarská verze byly přeloženy softwarem a nezkontrolovali je rodilí mluvčí.

## Přispějte za 5 minut

1. Vytvořte fork tohoto repozitáře.
2. Zkopírujte `data/widgets/example.json` do `data/widgets/<id>.json` a upravte jej (schéma v `schema.json`), poté spusťte `python scripts/validate.py`.
3. Napište `widgets/<id>/index.js` (viz `docs/widget-api.md`): `export function mount(container, api)` a `strings` ve všech osmi jazycích.
4. Otestujte čisté funkce v `test/widgets.test.mjs`, poté spusťte `npm test` a `node scripts/build.mjs`.
5. Otevřete pull request s znovu vygenerovaným `index.html`.

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Přispěná data: uveďte jejich zdroj; vydávají se pod toutéž licencí, pokud soubor neuvádí jinak.

## Podpora

Pokud je tento projekt užitečný, můžete [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se příkazem `@all-contributors please add @you for data` ve svém pull requestu.
