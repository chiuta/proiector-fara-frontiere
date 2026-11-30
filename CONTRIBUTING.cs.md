# Jak přispívat — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 2026-11-20

1. Forkněte tento repozitář.
2. Zkopírujte `data/widgets/example.json` do `data/widgets/<id>.json` a upravte ho (schéma v `schema.json`), poté spusťte `python scripts/validate.py`.
3. Napište `widgets/<id>/index.js` (viz `docs/widget-api.md`): `export function mount(container, api)` a `strings` ve všech osmi jazycích.
4. Otestujte čisté funkce v `test/widgets.test.mjs`, poté spusťte `npm test` a `node scripts/build.mjs`.
5. Otevřete pull request s znovu vygenerovaným `index.html`.

## Pravidla

- Jedna aktivita = jeden deskriptor (`data/widgets/<id>.json`) + jeden widget (`widgets/<id>/index.js`) + testy.
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidání aktivity

1. Přidejte `data/widgets/<id>.json` (vyjděte z `data/widgets/example.json`; schéma v `schema.json`) a spusťte `python scripts/validate.py`. `id`, název souboru, adresář pod `widgets/` a `entry` se musí shodovat. Uveďte co nejméně `permissions`, se kterými to funguje: `none`, `drawing`, `storage` nebo `download`; `camera` a `microphone` jsou vyhrazena a odmítají se (viz `docs/sandbox.md`).
2. Napište `widgets/<id>/index.js` jako modul ES (syntaxe ES2017, bez importů) s `export function mount(container, api)` a `export const strings` ve všech osmi jazycích (viz `docs/widget-api.md`). Žádná síť, žádné úložiště prohlížeče, žádný `parent`, žádný `eval`, žádné HTML sestavené z textu: `npm test` je odmítne a sestavovač odmítne `<!--`, `<script` a `</script` ve zdroji.
3. S každou zprávou z telefonu zacházejte jako s nedůvěryhodnou: kontrolujte typy, rozsahy a délky na projektoru, správné odpovědi a skóre držte tam a telefonům posílejte jen to, co potřebují. Změna tvaru zprávy nebo limitu v `src/engine.mjs` znamená zvýšit `PROTO` a aktualizovat `docs/protocol.md` (test porovnává jeho tabulku s kódem).
4. Widget ostylujte v `widgets/<id>/style.css` s vlastním prefixem tříd a proměnnými motivu. Dodržte dotykové cíle alespoň 44 pixelů, viditelný fokus, popisek u každého ovládacího prvku a živá oznámení (`api.announce`) pro to, co se mění na obrazovce; zkontrolujte vysoký kontrast a velký text.
5. Napište testy v `test/widgets.test.mjs` pro čisté funkce, které exportujete, jen s vymyšlenými daty, a spusťte `npm test`.
6. Spusťte `node scripts/build.mjs` a commitněte znovu vygenerované `index.html`, `sw.js` a `app.json` společně se `src/` a `widgets/`.
