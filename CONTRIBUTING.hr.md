# Doprinos — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/widgets/example.json` u `data/widgets/<id>.json` i uredite ga (shema u `schema.json`), zatim pokrenite `python scripts/validate.py`.
3. Napišite `widgets/<id>/index.js` (vidi `docs/widget-api.md`): `export function mount(container, api)` i `strings` na svih osam jezika.
4. Testirajte čiste funkcije u `test/widgets.test.mjs`, zatim pokrenite `npm test` i `node scripts/build.mjs`.
5. Otvorite pull request s ponovno generiranim `index.html`.

## Pravila

- Jedna aktivnost = jedan deskriptor (`data/widgets/<id>.json`) + jedan widget (`widgets/<id>/index.js`) + testovi.
- Uvijek navedite izvor.
- Doprinosite samo građom koju smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje aktivnosti

1. Dodajte `data/widgets/<id>.json` (krenite od `data/widgets/example.json`; shema u `schema.json`) i pokrenite `python scripts/validate.py`. `id`, naziv datoteke, direktorij pod `widgets/` i `entry` moraju se slagati. Navedite najmanje `permissions` koje rade: `none`, `drawing`, `storage` ili `download`; `camera` i `microphone` su rezervirane i odbijaju se (vidi `docs/sandbox.md`).
2. Napišite `widgets/<id>/index.js` kao ES modul (sintaksa ES2017, bez uvoza) s `export function mount(container, api)` i `export const strings` na svih osam jezika (vidi `docs/widget-api.md`). Bez mreže, bez pohrane preglednika, bez `parent`, bez `eval`, bez HTML-a građenog iz teksta: `npm test` ih odbija, a graditelj odbija `<!--`, `<script` i `</script` u izvoru.
3. Svaku poruku s telefona smatrajte nepouzdanom: provjerite vrste, raspone i duljine na projektoru, točne odgovore i rezultate držite tamo i telefonima šaljite samo ono što trebaju. Promjena oblika poruke ili ograničenja u `src/engine.mjs` znači podizanje `PROTO` i ažuriranje `docs/protocol.md` (test uspoređuje njegovu tablicu s kôdom).
4. Stilizirajte widget u `widgets/<id>/style.css` s vlastitim prefiksom klase i varijablama teme. Zadržite dodirne mete od najmanje 44 piksela, vidljiv fokus, oznaku za svaku kontrolu i žive najave (`api.announce`) za ono što se mijenja na zaslonu; provjerite visoki kontrast i veliki tekst.
5. Napišite testove u `test/widgets.test.mjs` za čiste funkcije koje izvozite, samo s izmišljenim podacima, i pokrenite `npm test`.
6. Pokrenite `node scripts/build.mjs` i commitajte ponovno generirane `index.html`, `sw.js` i `app.json` zajedno s `src/` i `widgets/`.
