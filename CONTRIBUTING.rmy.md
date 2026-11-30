# Kontribucia — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versia: 0.2.1 · Palutno paruvipe: 2026-11-20

1. Fork-in kaja repozitorie.
2. Kopiin `data/widgets/example.json` ke `data/widgets/<id>.json` thaj paruv les (schema ande `schema.json`), atunči ćel `python scripts/validate.py`.
3. Ramo `widgets/<id>/index.js` (dikh `docs/widget-api.md`): `export function mount(container, api)` thaj `strings` ande sa e oxto čhiba.
4. Probin e ćiste funkcie ande `test/widgets.test.mjs`, atunči ćel `npm test` thaj `node scripts/build.mjs`.
5. Putr jekh pull request le nevo kerdo `index.html`.

## Rukha

- Jekh aktivitato = jekh descriptor (`data/widgets/<id>.json`) + jekh widget (`widgets/<id>/index.js`) + testi.
- Sagda ćhin jekh sursa.
- Del numa material save šaj te des legalo (bi kopiime lilvara le autoreskere zakonenca).
- Av lašo: dikh o Code of Conduct.

## Te thos jekh aktivitato

1. Thov `data/widgets/<id>.json` (startin katar `data/widgets/example.json`; schema ande `schema.json`) thaj ćel `python scripts/validate.py`. O `id`, o anav le fișierosko, o dosar tele `widgets/` thaj `entry` si te džan jekhetane. Ramo e maj cikne `permissions` save kerenbuti: `none`, `drawing`, `storage` vaj `download`; `camera` thaj `microphone` si ačhade thaj odhivde (dikh `docs/sandbox.md`).
2. Ramo `widgets/<id>/index.js` sar jekh ES module (ES2017 sintaksa, bi imports) le `export function mount(container, api)` thaj `export const strings` ande sa e oxto čhiba (dikh `docs/widget-api.md`). Bi rjeta, bi browser storage, bi `parent`, bi `eval`, bi HTML kerdo katar lilvaro: `npm test` odhivel len, thaj o builder odhivel `<!--`, `<script` thaj `</script` ande sursa.
3. Dikh sako mesaj katar jekh telefono sar bi pačiv: dikh tipura, intervali thaj lungimi pe o projector, ačhav odoj e ćaće rezposta thaj e score-ura, thaj bičhal e telefonurenge numa so kamen. Jekh paruvipe ke jekh mesaj formo vaj ke jekh limita ande `src/engine.mjs` phenel te bariares `PROTO` thaj te paruves `docs/protocol.md` (jekh test pharavel lesko tabela le kodosa).
4. Kere o stilo le widget-eske ande `widgets/<id>/style.css` le jekh class prefix tiro korkoro thaj e theme variabli. Ačhav e touch than sa tikne 44 pixeli, jekh dikhlo focus, jekh label pala sako kontrolo thaj živo phendipa (`api.announce`) pala so paruvelpe pe ekrano; dikh o baro kontrasto thaj o baro lilvaro.
5. Ramo testi ande `test/widgets.test.mjs` pala e ćiste funkcie save eksportines, numa le kerde data, thaj ćel `npm test`.
6. Ćel `node scripts/build.mjs` thaj commit-in e nevo kerde `index.html`, `sw.js` thaj `app.json` jekhetane le `src/` thaj `widgets/`.
