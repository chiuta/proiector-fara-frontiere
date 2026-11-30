# Prispievanie — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 2026-11-20

1. Forknite tento repozitár.
2. Skopírujte `data/widgets/example.json` do `data/widgets/<id>.json` a upravte ho (schéma v `schema.json`), potom spustite `python scripts/validate.py`.
3. Napíšte `widgets/<id>/index.js` (pozri `docs/widget-api.md`): `export function mount(container, api)` a `strings` vo všetkých ôsmich jazykoch.
4. Otestujte čisté funkcie v `test/widgets.test.mjs`, potom spustite `npm test` a `node scripts/build.mjs`.
5. Otvorte pull request s novo vygenerovaným `index.html`.

## Pravidlá

- Jedna aktivita = jeden deskriptor (`data/widgets/<id>.json`) + jeden widget (`widgets/<id>/index.js`) + testy.
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte láskaví: pozri Kódex správania.

## Pridanie aktivity

1. Pridajte `data/widgets/<id>.json` (začnite od `data/widgets/example.json`; schéma v `schema.json`) a spustite `python scripts/validate.py`. `id`, názov súboru, adresár pod `widgets/` a `entry` sa musia zhodovať. Uveďte čo najmenej `permissions`, ktoré fungujú: `none`, `drawing`, `storage` alebo `download`; `camera` a `microphone` sú vyhradené a odmietnuté (pozri `docs/sandbox.md`).
2. Napíšte `widgets/<id>/index.js` ako modul ES (syntax ES2017, bez importov) s `export function mount(container, api)` a `export const strings` vo všetkých ôsmich jazykoch (pozri `docs/widget-api.md`). Žiadna sieť, žiadne úložisko prehliadača, žiadny `parent`, žiadny `eval`, žiadne HTML vytvorené z textu: `npm test` ich odmietne a zostavovač odmietne `<!--`, `<script` a `</script` v zdroji.
3. Každú správu z telefónu považujte za nedôveryhodnú: kontrolujte typy, rozsahy a dĺžky na projektore, správne odpovede a skóre držte tam a telefónom posielajte iba to, čo potrebujú. Zmena tvaru správy alebo limitu v `src/engine.mjs` znamená zvýšiť `PROTO` a aktualizovať `docs/protocol.md` (test porovnáva jeho tabuľku s kódom).
4. Štylizujte widget v `widgets/<id>/style.css` s vlastnou predponou tried a premennými témy. Zachovajte dotykové ciele aspoň 44 pixelov, viditeľný fokus, štítok pre každý ovládací prvok a živé oznamy (`api.announce`) pre to, čo sa mení na obrazovke; skontrolujte vysoký kontrast a veľký text.
5. Napíšte testy v `test/widgets.test.mjs` pre čisté funkcie, ktoré exportujete, iba s vymyslenými dátami, a spustite `npm test`.
6. Spustite `node scripts/build.mjs` a commitnite novo vygenerované `index.html`, `sw.js` a `app.json` spolu so `src/` a `widgets/`.
