# Придонесување — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · **Македонски** · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последно ажурирање: 2026-11-20

1. Направете fork на ова складиште.
2. Копирајте го `data/widgets/example.json` во `data/widgets/<id>.json` и уредете го (шемата е во `schema.json`), потоа извршете `python scripts/validate.py`.
3. Напишете `widgets/<id>/index.js` (видете `docs/widget-api.md`): `export function mount(container, api)` и `strings` на сите осум јазици.
4. Тестирајте ги чистите функции во `test/widgets.test.mjs`, потоа извршете `npm test` и `node scripts/build.mjs`.
5. Отворете pull request со повторно генерираниот `index.html`.

## Правила

- Една активност = еден дескриптор (`data/widgets/<id>.json`) + еден додаток (`widgets/<id>/index.js`) + тестови.
- Секогаш наведете извор.
- Придонесувајте само материјал што законски смеете да го споделите (без копиран текст заштитен со авторски права).
- Бидете љубезни: видете го Кодексот на однесување.

## Додавање активност

1. Додајте `data/widgets/<id>.json` (почнете од `data/widgets/example.json`; шемата е во `schema.json`) и извршете `python scripts/validate.py`. `id`, името на датотеката, директориумот под `widgets/` и `entry` мора да се совпаѓаат. Наведете најмалку `permissions` што работат: `none`, `drawing`, `storage` или `download`; `camera` и `microphone` се резервирани и одбиени (видете `docs/sandbox.md`).
2. Напишете `widgets/<id>/index.js` како ES-модул (синтакса ES2017, без import) со `export function mount(container, api)` и `export const strings` на сите осум јазици (видете `docs/widget-api.md`). Без мрежа, без складиште на прелистувачот, без `parent`, без `eval`, без HTML изграден од текст: `npm test` ги одбива, а градителот ги одбива `<!--`, `<script` и `</script` во изворот.
3. Третирајте ја секоја порака од телефон како недоверлива: проверувајте типови, опсези и должини на проекторот, чувајте ги точните одговори и поените таму и испраќајте им на телефоните само она што им треба. Промена на обликот на порака или на ограничување во `src/engine.mjs` значи подигање на `PROTO` и ажурирање на `docs/protocol.md` (тест ја споредува неговата табела со кодот).
4. Стилизирајте го додатокот во `widgets/<id>/style.css` со сопствен префикс на класите и променливите на темата. Задржете допирни површини од најмалку 44 пиксели, видлив фокус, ознака за секоја контрола и живи најави (`api.announce`) за она што се менува на екранот; проверете висок контраст и голем текст.
5. Напишете тестови во `test/widgets.test.mjs` за чистите функции што ги извезувате, само со измислени податоци, и извршете `npm test`.
6. Извршете `node scripts/build.mjs` и направете commit на повторно генерираните `index.html`, `sw.js` и `app.json` заедно со `src/` и `widgets/`.
