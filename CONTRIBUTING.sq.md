# Kontribut — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij depoje.
2. Kopjoni `data/widgets/example.json` te `data/widgets/<id>.json` dhe redaktojeni (skema te `schema.json`), pastaj ekzekutoni `python scripts/validate.py`.
3. Shkruani `widgets/<id>/index.js` (shih `docs/widget-api.md`): `export function mount(container, api)` dhe `strings` në të tetë gjuhët.
4. Testoni funksionet e pastra te `test/widgets.test.mjs`, pastaj ekzekutoni `npm test` dhe `node scripts/build.mjs`.
5. Hapni një pull request me `index.html` të rigjeneruar.

## Rregullat

- Një aktivitet = një përshkrues (`data/widgets/<id>.json`) + një widget (`widgets/<id>/index.js`) + teste.
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i një aktiviteti

1. Shtoni `data/widgets/<id>.json` (filloni nga `data/widgets/example.json`; skema te `schema.json`) dhe ekzekutoni `python scripts/validate.py`. `id`, emri i skedarit, drejtoria nën `widgets/` dhe `entry` duhet të përputhen. Listoni sa më pak `permissions` që funksionojnë: `none`, `drawing`, `storage` ose `download`; `camera` dhe `microphone` janë të rezervuara dhe refuzohen (shih `docs/sandbox.md`).
2. Shkruani `widgets/<id>/index.js` si modul ES (sintaksë ES2017, pa import) me `export function mount(container, api)` dhe `export const strings` në të tetë gjuhët (shih `docs/widget-api.md`). Pa rrjet, pa ruajtje shfletuesi, pa `parent`, pa `eval`, pa HTML të ndërtuar nga teksti: `npm test` i refuzon, dhe ndërtuesi refuzon `<!--`, `<script` dhe `</script` në burim.
3. Trajtojeni çdo mesazh nga një telefon si të pabesuar: kontrolloni llojet, intervalet dhe gjatësitë te projektori, mbani aty përgjigjet e sakta dhe pikët, dhe dërgojuni telefonave vetëm çfarë u duhet. Një ndryshim i formës së mesazhit ose i një kufiri te `src/engine.mjs` do të thotë ngritje e `PROTO` dhe përditësim i `docs/protocol.md` (një test krahason tabelën e tij me kodin).
4. Stiloni widget-in te `widgets/<id>/style.css` me një prefiks klase të vetin dhe ndryshoret e temës. Mbani objektiva prekjeje prej të paktën 44 pikselësh, një fokus të dukshëm, një etiketë për çdo kontroll dhe njoftime të drejtpërdrejta (`api.announce`) për çfarë ndryshon në ekran; kontrolloni kontrastin e lartë dhe tekstin e madh.
5. Shkruani teste te `test/widgets.test.mjs` për funksionet e pastra që eksportoni, vetëm me të dhëna të shpikura, dhe ekzekutoni `npm test`.
6. Ekzekutoni `node scripts/build.mjs` dhe bëni commit `index.html`, `sw.js` dhe `app.json` të rigjeneruara së bashku me `src/` dhe `widgets/`.
