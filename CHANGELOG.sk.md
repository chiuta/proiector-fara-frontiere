# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: keď prehliadač blokuje úložisko alebo ho nemá (`localStorage`/`sessionStorage` vyhadzujú chybu alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; dáta sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodičovského prvku, takže rad tlačidiel už nemôže vybehnúť mimo obrazovky (skupina sa nechá nedotknutá, keď by zväčšenie spôsobilo príliš veľkú šírku).

## [0.2.0] - 2026-11-17

### Added
- Stránka pre projektor a telefóny: jeden `index.html`, zostavený zo `src/` a `widgets/` pomocou `node scripts/build.mjs` (`--check` ho overuje), so zdieľanou obrazovkou, ovládacími prvkami a zobrazením telefónu v tom istom súbore.
- Párovanie bez servera výmenou kódov (snímky QR, fotografia kódu alebo vložený text), až 30 telefónov na reláciu; ovládacie prvky učiteľa na zamknutie alebo odomknutie, odstránenie telefónu, zobrazenie na celú obrazovku, udržanie obrazovky zapnutej a ukončenie relácie.
- Päť aktivít: odpočítavací časovač, anketa, kvíz, lepiace poznámky a tabuľa, s exportmi CSV, text a PNG, kde sa uplatňujú.
- API widgetov a izolácia každej aktivity v rámci v sandboxe, s oprávneniami `none`, `drawing`, `storage` a `download` (`camera` a `microphone` sú vyhradené a odmietnuté): `docs/widget-api.md` a `docs/sandbox.md`.
- Protokol projektor–telefón s jeho limitmi (telefóny, mená, veľkosti správ, rýchlosti, uložené dáta), relácia, ktorá sa znova synchronizuje, keď sa slabé pripojenie vráti, a exporty CSV, ktoré neutralizujú bunky začínajúce znakom vzorca: `docs/protocol.md`.
- Súbory kvízov ako JSON, obyčajný text alebo CSV, čítané tolerantným importérom a zdokumentované v angličtine a rumunčine v `docs/quiz-format.md`; formát „Undava“ sa netvrdí, pretože sa nenašla žiadna špecifikácia.
- Osem jazykov pre rozhranie a aktivity, jazyk a vzhľad (svetlý, tmavý, vysoký kontrast, veľký text) zvolené na každom zariadení a podpora klávesnice a čítačiek obrazovky.
- Testy: `npm test` (engine, limity protokolu, importér kvízov, widgety, preklady, súbory PWA, zostavenie a dokumentácia), test v prehliadači v hube so skutočnými pripojeniami WebRTC, nepriateľský widget a nepriateľské telefóny, a `docs/compat.md` so zoznamom kontrol pre skutočné zariadenia.
- README, CHANGELOG, CONTRIBUTING a ISSUES_GOOD_FIRST prepísané pre túto verziu v ôsmich jazykoch, s desiatimi dobrými prvými úlohami.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované zdieľanou súpravou (`fff-kit/pwa`); stránka po prvej návšteve cez HTTPS funguje offline.

### Changed
- `data/widgets/example.json` je teraz šablónový deskriptor (`my-widget`, s prekladmi v ôsmich jazykoch); deskriptor odpočítavacieho časovača sa presunul do `data/widgets/timer.json`, vedľa `poll`, `quiz`, `notes` a `whiteboard`.
- `widgets/timer/index.js` je teraz skutočný odpočítavací časovač namiesto ukážkového zástupného kódu.
- `schema.json`: `description` a `i18n` sú povinné (angličtina je povinná, ostatných sedem jazykov hlási validátor), `id` a `entry` musia mať pevný tvar a `permissions` akceptuje jedno až tri z `none`, `drawing`, `storage` a `download`; `camera` a `microphone` sa už neprijímajú.
- `scripts/validate.py` kontroluje aj to, že `id` sa rovná názvu súboru, že `entry` existuje a exportuje `mount`, že vyhradené oprávnenia sa odmietnu s jasnou správou a že preklady sú úplné (varovanie, alebo chyba s `--strict`).
- Workflow beží na Ubuntu 26.04 s Node.js 26 a spúšťa aj testy a kontrolu zostavenia.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
