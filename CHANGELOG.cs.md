# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyvolají chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: pomůcka, která zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přesáhnout obrazovku (skupina se nechá beze změny, pokud by zvětšení způsobilo, že by byla příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Stránka pro projektor a telefony: jeden `index.html`, sestavený ze `src/` a `widgets/` pomocí `node scripts/build.mjs` (`--check` ho ověřuje), se sdílenou obrazovkou, ovládacími prvky a pohledem telefonu ve stejném souboru.
- Párování bez serveru výměnou kódů (snímky QR, fotografie kódu nebo vložený text), až 30 telefonů na relaci; ovládací prvky učitele pro zamknutí nebo odemknutí, odebrání telefonu, zobrazení na celou obrazovku, udržení obrazovky vzhůru a ukončení relace.
- Pět aktivit: odpočítávací časovač, anketa, kvíz, lepicí lístky a tabule, s exporty do CSV, textu a PNG, kde se hodí.
- API widgetů a izolace každé aktivity v rámci v sandboxu, s oprávněními `none`, `drawing`, `storage` a `download` (`camera` a `microphone` jsou vyhrazena a odmítají se): `docs/widget-api.md` a `docs/sandbox.md`.
- Protokol projektor–telefon s jeho limity (telefony, jména, velikosti zpráv, četnosti, uložená data), relace, která se znovu synchronizuje, když se slabé připojení vrátí, a exporty CSV, které neutralizují buňky začínající znakem vzorce: `docs/protocol.md`.
- Soubory kvízů jako JSON, prostý text nebo CSV, čtené tolerantním importérem a zdokumentované v angličtině a rumunštině v `docs/quiz-format.md`; formát „Undava“ se netvrdí, protože nebyla nalezena žádná specifikace.
- Osm jazyků pro rozhraní a aktivity, jazyk a vzhled (světlý, tmavý, vysoký kontrast, velký text) volené na každém zařízení a podpora klávesnice a čteček obrazovky.
- Testy: `npm test` (engine, limity protokolu, importér kvízů, widgety, překlady, soubory PWA, sestavení a dokumentace), test v prohlížeči v hubu se skutečnými spojeními WebRTC, nepřátelským widgetem a nepřátelskými telefony a `docs/compat.md` s kontrolním seznamem pro skutečná zařízení.
- README, CHANGELOG, CONTRIBUTING a ISSUES_GOOD_FIRST přepsány pro tuto verzi v osmi jazycích, s deseti úlohami vhodnými pro začátek.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované sdílenou sadou (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- `data/widgets/example.json` je nyní šablonový deskriptor (`my-widget`, s překlady do osmi jazyků); deskriptor odpočítávacího časovače se přesunul do `data/widgets/timer.json`, vedle `poll`, `quiz`, `notes` a `whiteboard`.
- `widgets/timer/index.js` je nyní skutečný odpočítávací časovač místo ukázkového zástupného kódu.
- `schema.json`: `description` a `i18n` jsou povinné (angličtina je povinná, ostatních sedm jazyků hlásí validátor), `id` a `entry` musí mít pevný tvar a `permissions` přijímá jedno až tři z `none`, `drawing`, `storage` a `download`; `camera` a `microphone` se již nepřijímají.
- `scripts/validate.py` také kontroluje, že `id` se rovná názvu souboru, že `entry` existuje a exportuje `mount`, že vyhrazená oprávnění jsou odmítnuta s jasnou zprávou a že překlady jsou úplné (varování, nebo chyba s `--strict`).
- Workflow běží na Ubuntu 26.04 s Node.js 26 a spouští také testy a kontrolu sestavení.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
