# Acta mutationum

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · **Latina**

Forma: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: cum navigatrum repositorium impedit vel non habet (`localStorage`/`sessionStorage` errorem iaciunt vel desunt), pagina nunc cum repositorio temporario in memoria incipit pro eo quod sisteretur; data post paginam clausam non servantur.
- fff-kit 1.8.1: ductus qui parva instrumenta regendi ad 44 px amplificat nunc etiam latitudinem corporis paginae et parentis metitur, ita ut series pulsatorum e screen excurrere iam non possit (grex intactus relinquitur cum amplificatio eum nimis latum faceret).

## [0.2.0] - 2026-11-17

### Added
- Pagina proiectoris et telephoni: unum `index.html`, ex `src/` et `widgets/` per `node scripts/build.mjs` aedificatum (`--check` id verificat), cum screen communi, regiminibus et visu telephoni in eodem fasciculo.
- Copulatio sine servitore per permutationem codicum (quadra QR, photographia codicis vel textus insertus), usque ad 30 telephona per sessionem; regimina magistri ad claudendum vel aperiendum, telephonum removendum, plenum screen ostendendum, screen vigilans servandum et sessionem finiendam.
- Quinque activitates: horologium retrogradum, suffragium, quiz, notae adhaesivae et tabula alba, cum exportationibus CSV, textus et PNG ubi valent.
- API widget et isolatio cuiusque activitatis in quadro sandbox, cum permissionibus `none`, `drawing`, `storage` et `download` (`camera` et `microphone` reservantur et recusantur): `docs/widget-api.md` et `docs/sandbox.md`.
- Protocollum proiector–telephonum cum limitibus suis (telephona, nomina, magnitudines nuntiorum, frequentiae, data servata), sessio quae se resynchronizat cum nexus infirmus redit, et exportationes CSV quae cellas a charactere formulae incipientes neutralizant: `docs/protocol.md`.
- Fasciculi quiz ut JSON, textus simplex vel CSV, ab importatore tolerante lecti et Anglice et Romanice in `docs/quiz-format.md` documentati; forma “Undava” non asseritur, quia nulla specificatio inventa est.
- Octo linguae pro interfacie et activitatibus, lingua et species (clara, obscura, contrastus magnus, textus magnus) in quoque instrumento electae, et sustentatio tabulati et lectoris screen.
- Probationes: `npm test` (motor, limites protocolli, importator quiz, widgets, translationes, fasciculi PWA, aedificatio et documentatio), probatio navigatri in hub cum veris nexibus WebRTC, widget hostile et telephona hostilia, et `docs/compat.md` cum indice inspectionis pro veris instrumentis.
- README, CHANGELOG, CONTRIBUTING et ISSUES_GOOD_FIRST pro hac versione in octo linguis rescripta, cum decem primis quaestionibus bonis.
- ISSUES_GOOD_FIRST et CODE_OF_CONDUCT in omnes octo linguas translata.
- README Anglice, Romanice, Gallice, Italice, Hispanice, Lusitane, Theodisce et Hungarice: sectiones de statu et ambitu disposito (ex `ISSUES_GOOD_FIRST.md` derivatae).
- Installabile (PWA): `manifest.webmanifest`, `sw.js` et icones a kit communi generatae (`fff-kit/pwa`); pagina post primam visitationem per HTTPS offline operatur.

### Changed
- `data/widgets/example.json` nunc est descriptor exemplaris (`my-widget`, cum translationibus in octo linguis); descriptor horologii retrogradi ad `data/widgets/timer.json` translatus est, iuxta `poll`, `quiz`, `notes` et `whiteboard`.
- `widgets/timer/index.js` nunc est verum horologium retrogradum pro stipite demonstrationis.
- `schema.json`: `description` et `i18n` requiruntur (Anglica requiritur, aliae septem linguae a validatore referuntur), `id` et `entry` formam fixam sequi debent, et `permissions` unam ad tres ex `none`, `drawing`, `storage` et `download` accipit; `camera` et `microphone` non iam accipiuntur.
- `scripts/validate.py` etiam inspicit ut `id` nomini fasciculi aequetur, ut `entry` exstet et `mount` exportet, ut permissiones reservatae cum nuntio claro recusentur, et ut translationes completae sint (monitum, vel error cum `--strict`).
- Fluxus operis in Ubuntu 26.04 cum Node.js 26 currit et etiam probationes et inspectionem aedificationis currit.

## [0.1.0] - 2026-11-13

### Added
- Schema initiale: structura, schema datorum vel primae exempla, ductus contributionis in octo linguis.
