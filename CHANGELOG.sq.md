# Ditari i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kur shfletuesi bllokon ose nuk ka ruajtje (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk mbahen pasi faqja mbyllet.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Faqja e projektorit dhe telefonave: një `index.html`, i ndërtuar nga `src/` dhe `widgets/` me `node scripts/build.mjs` (`--check` e verifikon), me ekranin e përbashkët, kontrollet dhe pamjen e telefonit në të njëjtin skedar.
- Çiftim pa server duke shkëmbyer kode (kuadro QR, një fotografi e kodit ose tekst i ngjitur), deri në 30 telefona për seancë; kontrolle për mësuesin për të kyçur ose zhkyçur, hequr një telefon, shfaqur në ekran të plotë, mbajtur ekranin zgjuar dhe mbyllur seancën.
- Pesë aktivitete: kohëmatës mbrapsht, sondazh, kuiz, shënime ngjitëse dhe tabelë, me eksporte CSV, tekst dhe PNG ku zbatohen.
- API-ja e widget-eve dhe izolimi i çdo aktiviteti në një kuadër të izoluar, me lejet `none`, `drawing`, `storage` dhe `download` (`camera` dhe `microphone` janë të rezervuara dhe të refuzuara): `docs/widget-api.md` dhe `docs/sandbox.md`.
- Protokolli projektor–telefon me kufijtë e tij (telefona, emra, madhësi mesazhesh, shpejtësi, të dhëna të ruajtura), një seancë që risinkronizohet kur një lidhje e dobët kthehet, dhe eksporte CSV që neutralizojnë qelizat që fillojnë me karakter formule: `docs/protocol.md`.
- Skedarë kuizi si JSON, tekst i thjeshtë ose CSV, të lexuar nga një importues tolerant dhe të dokumentuar në anglisht dhe rumanisht te `docs/quiz-format.md`; formati “Undava” nuk pretendohet, sepse nuk u gjet asnjë specifikim.
- Tetë gjuhë për ndërfaqen dhe aktivitetet, një gjuhë dhe pamje (e çelët, e errët, kontrast i lartë, tekst i madh) e zgjedhur në çdo pajisje, dhe mbështetje për tastierë dhe lexues ekrani.
- Teste: `npm test` (motori, kufijtë e protokollit, importuesi i kuizeve, widget-et, përkthimet, skedarët PWA, ndërtimi dhe dokumentacioni), një test shfletuesi në hub me lidhje reale WebRTC, një widget armiqësor dhe telefona armiqësorë, dhe `docs/compat.md` me një listë kontrolli për pajisje reale.
- README, CHANGELOG, CONTRIBUTING dhe ISSUES_GOOD_FIRST të rishkruara për këtë version në tetë gjuhë, me dhjetë çështje të mira për fillim.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT u përkthyen në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksionet e gjendjes dhe të shtrirjes së planifikuar (nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikona të gjeneruara nga kiti i përbashkët (`fff-kit/pwa`); faqja funksionon jashtë linje pas vizitës së parë mbi HTTPS.

### Changed
- `data/widgets/example.json` tani është një përshkrues shablloni (`my-widget`, me përkthime në tetë gjuhë); përshkruesi i kohëmatësit mbrapsht u zhvendos te `data/widgets/timer.json`, pranë `poll`, `quiz`, `notes` dhe `whiteboard`.
- `widgets/timer/index.js` tani është kohëmatësi i vërtetë mbrapsht në vend të stub-it demonstrues.
- `schema.json`: `description` dhe `i18n` janë të detyrueshme (anglishtja kërkohet, shtatë gjuhët e tjera raportohen nga validuesi), `id` dhe `entry` duhet të ndjekin një formë të caktuar, dhe `permissions` pranon një deri në tri nga `none`, `drawing`, `storage` dhe `download`; `camera` dhe `microphone` nuk pranohen më.
- `scripts/validate.py` kontrollon edhe që `id` barazohet me emrin e skedarit, që `entry` ekziston dhe eksporton `mount`, që lejet e rezervuara refuzohen me mesazh të qartë, dhe që përkthimet janë të plota (paralajmërim, ose gabim me `--strict`).
- Workflow-ja ekzekutohet në Ubuntu 26.04 me Node.js 26 dhe ekzekuton edhe testet dhe kontrollin e ndërtimit.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
