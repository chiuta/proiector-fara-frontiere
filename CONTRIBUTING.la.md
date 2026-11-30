# Contribuere — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-20

1. Hoc repositorium fork.
2. `data/widgets/example.json` in `data/widgets/<id>.json` copia et eum muta (schema in `schema.json`), deinde `python scripts/validate.py` curre.
3. `widgets/<id>/index.js` scribe (vide `docs/widget-api.md`): `export function mount(container, api)` et `strings` in omnibus octo linguis.
4. Functiones puras in `test/widgets.test.mjs` proba, deinde `npm test` et `node scripts/build.mjs` curre.
5. Pull request aperi cum `index.html` regenerato.

## Regulae

- Una activitas = unus descriptor (`data/widgets/<id>.json`) + unum widget (`widgets/<id>/index.js`) + probationes.
- Semper fontem cita.
- Solum materiam confer quam licite communicare potes (nullus textus sub iure auctoris copiatus).
- Benignus esto: vide Codicem Conduct.

## Activitatem addere

1. `data/widgets/<id>.json` adde (a `data/widgets/example.json` incipe; schema in `schema.json`) et `python scripts/validate.py` curre. `id`, nomen fasciculi, directorium sub `widgets/` et `entry` congruere debent. Paucissimas `permissions` quae sufficiunt enumera: `none`, `drawing`, `storage` vel `download`; `camera` et `microphone` reservantur et recusantur (vide `docs/sandbox.md`).
2. `widgets/<id>/index.js` ut modulum ES scribe (syntaxis ES2017, nullae importationes) cum `export function mount(container, api)` et `export const strings` in omnibus octo linguis (vide `docs/widget-api.md`). Nulla rete, nullum repositorium navigatri, nullum `parent`, nullum `eval`, nullum HTML ex textu aedificatum: `npm test` ea recusat, et aedificator `<!--`, `<script` et `</script` in fonte recusat.
3. Omnem nuntium a telephono ut non fidum tracta: genera, ambitus et longitudines in proiectore inspice, responsa recta et puncta ibi serva, et telephonis solum quod requirunt mitte. Mutatio formae nuntii vel limitis in `src/engine.mjs` significat `PROTO` augere et `docs/protocol.md` renovare (probatio tabulam eius cum codice comparat).
4. Widget in `widgets/<id>/style.css` cum praefixo classis tuo et variabilibus thematis forma. Obiecta tactus saltem 44 pixelorum, focum visibilem, titulum pro omni regimine et nuntiationes vivas (`api.announce`) pro his quae in screen mutantur serva; contrastum magnum et textum magnum inspice.
5. Probationes in `test/widgets.test.mjs` pro functionibus puris quas exportas scribe, cum datis solum fictis, et `npm test` curre.
6. `node scripts/build.mjs` curre et `index.html`, `sw.js` et `app.json` regenerata cum `src/` et `widgets/` committe.
