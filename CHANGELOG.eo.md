# Ŝanĝaro

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas konservejon (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun startas per provizora konservejo en memoro anstataŭ halti; datumoj ne restas post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn kontrolojn al 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, tiel ke vico de butonoj ne plu povas elflui el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La projekcia kaj telefona paĝo: unu `index.html`, konstruita el `src/` kaj `widgets/` per `node scripts/build.mjs` (`--check` kontrolas ĝin), kun la komuna ekrano, la kontroloj kaj la telefona vido en la sama dosiero.
- Parigo sen servilo per interŝanĝo de kodoj (QR-kadroj, foto de la kodo aŭ algluita teksto), ĝis 30 telefonoj por sesio; instruistaj kontroloj por ŝlosi aŭ malŝlosi, forigi telefonon, montri plenekrane, teni la ekranon maldorma kaj fini la sesion.
- Kvin agadoj: kontraŭnombra tempomezurilo, balotado, kvizo, glumemoriloj kaj blanka tabulo, kun CSV-, teksta kaj PNG-eksportoj kie ili aplikiĝas.
- La API de fenestraĵoj kaj la izolo de ĉiu agado en sablokesta kadro, kun la permesoj `none`, `drawing`, `storage` kaj `download` (`camera` kaj `microphone` estas rezervitaj kaj rifuzataj): `docs/widget-api.md` kaj `docs/sandbox.md`.
- La protokolo projektoro–telefono kun siaj limoj (telefonoj, nomoj, mesaĝaj grandoj, rapidoj, konservitaj datumoj), sesio, kiu resinkroniĝas kiam malforta konekto revenas, kaj CSV-eksportoj, kiuj neŭtraligas ĉelojn komencatajn per formula signo: `docs/protocol.md`.
- Kvizaj dosieroj kiel JSON, simpla teksto aŭ CSV, legataj de tolerema importilo kaj dokumentitaj en la angla kaj rumana en `docs/quiz-format.md`; la formato “Undava” ne estas aserata, ĉar neniu specifo estis trovita.
- Ok lingvoj por la interfaco kaj la agadoj, lingvo kaj aspekto (hela, malhela, alta kontrasto, granda teksto) elektitaj sur ĉiu aparato, kaj subteno de klavaro kaj ekranlegilo.
- Testoj: `npm test` (motoro, protokolaj limoj, kviza importilo, fenestraĵoj, tradukoj, PWA-dosieroj, konstruo kaj dokumentaro), retumila testo en la hub kun realaj WebRTC-konektoj, malamika fenestraĵo kaj malamikaj telefonoj, kaj `docs/compat.md` kun kontrolisto por realaj aparatoj.
- README, CHANGELOG, CONTRIBUTING kaj ISSUES_GOOD_FIRST reskribitaj por ĉi tiu versio en ok lingvoj, kun dek bonaj unuaj problemoj.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- `data/widgets/example.json` nun estas ŝablona priskribilo (`my-widget`, kun tradukoj en ok lingvoj); la priskribilo de la kontraŭnombra tempomezurilo translokiĝis al `data/widgets/timer.json`, apud `poll`, `quiz`, `notes` kaj `whiteboard`.
- `widgets/timer/index.js` nun estas la reala kontraŭnombra tempomezurilo anstataŭ la demonstra ŝtopilo.
- `schema.json`: `description` kaj `i18n` estas postulataj (la angla estas postulata, la aliaj sep lingvoj estas raportataj de la validigilo), `id` kaj `entry` devas sekvi fiksitan formon, kaj `permissions` akceptas unu ĝis tri el `none`, `drawing`, `storage` kaj `download`; `camera` kaj `microphone` ne plu estas akceptataj.
- `scripts/validate.py` kontrolas ankaŭ, ke `id` egalas la dosiernomon, ke `entry` ekzistas kaj eksportas `mount`, ke la rezervitaj permesoj estas rifuzataj per klara mesaĝo, kaj ke tradukoj estas kompletaj (averto, aŭ eraro kun `--strict`).
- La laborfluo funkcias sur Ubuntu 26.04 kun Node.js 26 kaj ankaŭ ruligas la testojn kaj la konstrukontrolon.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
