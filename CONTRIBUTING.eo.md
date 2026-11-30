# Kontribui — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kopiu `data/widgets/example.json` al `data/widgets/<id>.json` kaj redaktu ĝin (skemo en `schema.json`), poste ruligu `python scripts/validate.py`.
3. Skribu `widgets/<id>/index.js` (vidu `docs/widget-api.md`): `export function mount(container, api)` kaj `strings` en ĉiuj ok lingvoj.
4. Testu la purajn funkciojn en `test/widgets.test.mjs`, poste ruligu `npm test` kaj `node scripts/build.mjs`.
5. Malfermu tirpeton (pull request) kun la regenerita `index.html`.

## Reguloj

- Unu agado = unu priskribilo (`data/widgets/<id>.json`) + unu fenestraĵo (`widgets/<id>/index.js`) + testoj.
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi laŭleĝe rajtas kunhavigi (neniu kopiita kopirajtigita teksto).
- Estu afabla: vidu la Konduto-Kodon.

## Aldono de agado

1. Aldonu `data/widgets/<id>.json` (komencu el `data/widgets/example.json`; skemo en `schema.json`) kaj ruligu `python scripts/validate.py`. La `id`, la dosiernomo, la dosierujo sub `widgets/` kaj `entry` devas akordi. Listu la plej malmultajn `permissions`, kiuj funkcias: `none`, `drawing`, `storage` aŭ `download`; `camera` kaj `microphone` estas rezervitaj kaj rifuzataj (vidu `docs/sandbox.md`).
2. Skribu `widgets/<id>/index.js` kiel ES-modulon (sintakso ES2017, neniuj importoj) kun `export function mount(container, api)` kaj `export const strings` en ĉiuj ok lingvoj (vidu `docs/widget-api.md`). Neniu reto, neniu retumila konservejo, neniu `parent`, neniu `eval`, neniu HTML konstruita el teksto: `npm test` rifuzas ilin, kaj la konstruilo rifuzas `<!--`, `<script` kaj `</script` en la fonto.
3. Traktu ĉiun mesaĝon el telefono kiel nefidindan: kontrolu tipojn, amplekojn kaj longojn sur la projektoro, tenu ĝustajn respondojn kaj poentojn tie, kaj sendu al telefonoj nur tion, kion ili bezonas. Ŝanĝo de mesaĝa formo aŭ de limo en `src/engine.mjs` signifas altigi `PROTO` kaj ĝisdatigi `docs/protocol.md` (testo komparas ĝian tabelon kun la kodo).
4. Stilu la fenestraĵon en `widgets/<id>/style.css` per propra klasa prefikso kaj la temaj variabloj. Konservu tuŝcelojn de almenaŭ 44 pikseloj, videblan fokuson, etikedon por ĉiu kontrolo kaj vivajn anoncojn (`api.announce`) por tio, kio ŝanĝiĝas sur la ekrano; kontrolu altan kontraston kaj grandan tekston.
5. Skribu testojn en `test/widgets.test.mjs` por la puraj funkcioj, kiujn vi eksportas, nur per elpensitaj datumoj, kaj ruligu `npm test`.
6. Ruligu `node scripts/build.mjs` kaj enmetu (commit) la regeneritajn `index.html`, `sw.js` kaj `app.json` kune kun `src/` kaj `widgets/`.
