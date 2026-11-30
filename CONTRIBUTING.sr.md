# Допринос — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · **Српски** · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последње ажурирање: 2026-11-20

1. Направите fork овог репозиторијума.
2. Копирајте `data/widgets/example.json` у `data/widgets/<id>.json` и уредите га (шема у `schema.json`), затим покрените `python scripts/validate.py`.
3. Напишите `widgets/<id>/index.js` (видети `docs/widget-api.md`): `export function mount(container, api)` и `strings` на свих осам језика.
4. Тестирајте чисте функције у `test/widgets.test.mjs`, затим покрените `npm test` и `node scripts/build.mjs`.
5. Отворите pull request са поново генерисаним `index.html`.

## Правила

- Једна активност = један дескриптор (`data/widgets/<id>.json`) + један виџет (`widgets/<id>/index.js`) + тестови.
- Увек наведите извор.
- Доприносите само материјалом који смете законито да делите (без копираног текста заштићеног ауторским правом).
- Будите љубазни: видети Кодекс понашања.

## Додавање активности

1. Додајте `data/widgets/<id>.json` (почните од `data/widgets/example.json`; шема у `schema.json`) и покрените `python scripts/validate.py`. `id`, име датотеке, директоријум испод `widgets/` и `entry` морају се слагати. Наведите најмање `permissions` које раде: `none`, `drawing`, `storage` или `download`; `camera` и `microphone` су резервисане и одбијају се (видети `docs/sandbox.md`).
2. Напишите `widgets/<id>/index.js` као ES модул (ES2017 синтакса, без увоза) са `export function mount(container, api)` и `export const strings` на свих осам језика (видети `docs/widget-api.md`). Без мреже, без складишта прегледача, без `parent`, без `eval`, без HTML-а склопљеног из текста: `npm test` их одбија, а градитељ одбија `<!--`, `<script` и `</script` у извору.
3. Сваку поруку са телефона третирајте као непоуздану: проверите типове, опсеге и дужине на пројектору, тачне одговоре и резултате држите тамо, а телефонима шаљите само оно што им треба. Промена облика поруке или ограничења у `src/engine.mjs` значи подизање `PROTO` и ажурирање `docs/protocol.md` (тест пореди његову табелу са кодом).
4. Стилизујте виџет у `widgets/<id>/style.css` са сопственим префиксом класа и променљивима теме. Задржите површине за додир од најмање 44 пиксела, видљив фокус, ознаку за сваку контролу и живе најаве (`api.announce`) за оно што се мења на екрану; проверите висок контраст и велики текст.
5. Напишите тестове у `test/widgets.test.mjs` за чисте функције које извозите, само са измишљеним подацима, и покрените `npm test`.
6. Покрените `node scripts/build.mjs` и commit-ујте поново генерисане `index.html`, `sw.js` и `app.json` заједно са `src/` и `widgets/`.
