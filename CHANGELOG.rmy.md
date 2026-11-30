# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Paruvdo
- fff-kit 1.8.1: kana o browseri phandel vaj na si les than te thovel (`localStorage`/`sessionStorage` den greša vaj na si), e phurd akana startinel le jekh temporaro storage ande memorie ando than te ačhel; e data na ačhen pale sar phandes e phurd.
- fff-kit 1.8.1: o ghido save bariarel e tikne kontroluri dži ke 44 px akana ćhinel ni e phariba le phurdako body thaj le dadeskoro, aleske jekh rindo butonura maj na šaj te nikjalel avri katar o ekrano (e grupa na si parudi te o bariaripe ka kerel la but phari).

## [0.2.0] - 2026-11-17

### Thodo
- E phurd le projectorosko thaj le telefonoskiri: jekh `index.html`, kerdo katar `src/` thaj `widgets/` le `node scripts/build.mjs` (`--check` dikhel les), le jekhetano ekrano, le kontroluri thaj e telefonoskiri dikhiben ando isto fișieri.
- Phandlipe bi serveri prin paruvipe le kodengoro (QR frame-ura, jekh fotografia le kodoski vaj čhido lilvaro), dži ke 30 telefonura pe sesia; kontroluri le sikavitoreske te phandel vaj te putrel, te ćhivel avri jekh telefono, te sikavel sasto ekrano, te ačhavel o ekrano bišoverdo thaj te agorarel e sesia.
- Panč aktivitati: timer le palpale ginavipasa, anketa, quiz, lipime notice thaj whiteboard, le CSV, lilvaro thaj PNG export kaj kerenbuti.
- O widget API thaj o ćhido-avri le sakone aktivitatako ando jekh sandbox frame, le permisie `none`, `drawing`, `storage` thaj `download` (`camera` thaj `microphone` si ačhade thaj odhivde): `docs/widget-api.md` thaj `docs/sandbox.md`.
- O projector–telefono protokolo le peskre limitenca (telefonura, anava, mesaj baripa, rate-ura, thovde data), jekh sesia save sinhronizil pale kana avel palpale jekh slabo phandlipe, thaj CSV export save čhiven avri e cellure save startinen le jekh formula semno: `docs/protocol.md`.
- Quiz fișierura sar JSON, sade lilvaro vaj CSV, genle katar jekh tolerantno importer thaj dokumentuime ande Angleziko thaj Romanes ande `docs/quiz-format.md`; o formato “Undava” na si phendo, ke nijekh specifikacia na sas arakhli.
- Oxto čhiba pala o interfaso thaj e aktivitati, jekh čhib thaj jekh dikhiben (parno, kalo, baro kontrasto, baro lilvaro) alosardo pe sako device, thaj tastatura thaj screen-reader ažutipe.
- Testi: `npm test` (motorka, protokolosko limiti, quiz importer, widgets, prevodura, PWA fișierura, build thaj dokumentacia), jekh browser test ando hub le ćaće WebRTC phandlipenca, jekh dušmano widget thaj dušmane telefonura, thaj `docs/compat.md` le jekh checklist pala ćaće devices.
- README, CHANGELOG, CONTRIBUTING thaj ISSUES_GOOD_FIRST ramome pale pala kaja versia ande oxto čhiba, le deš laše angluna issue-nca.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ande sa e oxto čhiba.
- README ande Angleziko, Romanes, Fransuzeste, Italianeste, Spanioleste, Portugaleste, Nemcike thaj Ungrike: e sekcie pala status thaj pala o planuimo scop (kerde katar `ISSUES_GOOD_FIRST.md`).
- Šaj te instalinelpe (PWA): `manifest.webmanifest`, `sw.js` thaj ikoni kerde katar o shared kit (`fff-kit/pwa`); e phurd kerel buti offline palo angluno dikhiben prin HTTPS.

### Paruvdo
- `data/widgets/example.json` akana si jekh šablono descriptor (`my-widget`, le prevodura ande oxto čhiba); o descriptor le palpale-ginavipaskoro timer-esko gelo ke `data/widgets/timer.json`, paše uti `poll`, `quiz`, `notes` thaj `whiteboard`.
- `widgets/timer/index.js` akana si o ćaćo palpale-ginavipaskoro timer ando than le demonstracia stub.
- `schema.json`: `description` thaj `i18n` si mangle (o Angleziko si mangle, e avera efta čhiba si phende le validator-eske), `id` thaj `entry` si te džan pala jekh ćhindo formo, thaj `permissions` lel katar jekh dži ke trin katar `none`, `drawing`, `storage` thaj `download`; `camera` thaj `microphone` maj na si lele.
- `scripts/validate.py` dikhel ni ke `id` si jekh le fișierosko anavesa, ke `entry` si thaj eksportinel `mount`, ke e ačhade permisie si odhivde le jekh ćisto mesaj, thaj ke e prevodura si sasti (jekh sikhavipe, vaj jekh greša le `--strict`).
- O workflow ćelel pe Ubuntu 26.04 le Node.js 26 thaj ćelel ni e testi thaj o build check.

## [0.1.0] - 2026-11-13

### Thodo
- Angluno skeleto: struktura, schema le datenge vaj e angluna misali, ghidura pala kontribucie ande oxto čhiba.
