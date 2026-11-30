# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kada preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica sada počinje s privremenom pohranom u memoriji umjesto da stane; podaci se ne čuvaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red gumba više ne može iskliznuti sa zaslona (skupina se ne dira kada bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Stranica za projektor i telefon: jedan `index.html`, izgrađen iz `src/` i `widgets/` pomoću `node scripts/build.mjs` (`--check` ga provjerava), sa zajedničkim zaslonom, kontrolama i prikazom za telefon u istoj datoteci.
- Uparivanje bez poslužitelja razmjenom kôdova (QR okviri, fotografija kôda ili zalijepljeni tekst), do 30 telefona po sesiji; kontrole za nastavnika za zaključavanje ili otključavanje, uklanjanje telefona, prikaz preko cijelog zaslona, održavanje zaslona budnim i završetak sesije.
- Pet aktivnosti: odbrojavanje, anketa, kviz, ljepljive bilješke i ploča, s izvozom CSV, teksta i PNG-a gdje se primjenjuju.
- API widgeta i izolacija svake aktivnosti u okviru u pješčaniku, s dozvolama `none`, `drawing`, `storage` i `download` (`camera` i `microphone` su rezervirane i odbijaju se): `docs/widget-api.md` i `docs/sandbox.md`.
- Protokol projektor–telefon s njegovim ograničenjima (telefoni, imena, veličine poruka, brzine, pohranjeni podaci), sesija koja se ponovno sinkronizira kada se slaba veza vrati i izvozi CSV koji neutraliziraju ćelije koje počinju znakom formule: `docs/protocol.md`.
- Datoteke kvizova kao JSON, običan tekst ili CSV, koje čita tolerantan uvoznik i dokumentirane na engleskom i rumunjskom u `docs/quiz-format.md`; format „Undava” se ne tvrdi, jer specifikacija nije pronađena.
- Osam jezika za sučelje i aktivnosti, jezik i izgled (svijetli, tamni, visoki kontrast, veliki tekst) koji se bira na svakom uređaju te podrška za tipkovnicu i čitače zaslona.
- Testovi: `npm test` (pogon, ograničenja protokola, uvoznik kvizova, widgeti, prijevodi, PWA datoteke, izgradnja i dokumentacija), test preglednika u hubu s pravim WebRTC vezama, zlonamjernim widgetom i zlonamjernim telefonima te `docs/compat.md` s popisom za provjeru na pravim uređajima.
- README, CHANGELOG, CONTRIBUTING i ISSUES_GOOD_FIRST prepisani za ovu verziju na osam jezika, s deset dobrih prvih zadataka.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone koje generira zajednički komplet (`fff-kit/pwa`); stranica radi izvan mreže nakon prvog posjeta preko HTTPS-a.

### Changed
- `data/widgets/example.json` sada je predložak deskriptora (`my-widget`, s prijevodima na osam jezika); deskriptor odbrojavanja premješten je u `data/widgets/timer.json`, uz `poll`, `quiz`, `notes` i `whiteboard`.
- `widgets/timer/index.js` sada je pravo odbrojavanje umjesto demonstracijskog štapa.
- `schema.json`: `description` i `i18n` su obavezni (engleski je obavezan, ostalih sedam jezika prijavljuje validator), `id` i `entry` moraju slijediti fiksni oblik, a `permissions` prihvaća jednu do tri od `none`, `drawing`, `storage` i `download`; `camera` i `microphone` više se ne prihvaćaju.
- `scripts/validate.py` također provjerava da je `id` jednak nazivu datoteke, da `entry` postoji i izvozi `mount`, da se rezervirane dozvole odbijaju s jasnom porukom te da su prijevodi potpuni (upozorenje ili pogreška uz `--strict`).
- Tijek rada radi na Ubuntu 26.04 s Node.js 26 i također pokreće testove i provjeru izgradnje.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
