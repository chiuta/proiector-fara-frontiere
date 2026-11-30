# Принос — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · **Български** · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последно обновяване: 2026-11-20

1. Направете fork на това хранилище.
2. Копирайте `data/widgets/example.json` в `data/widgets/<id>.json` и го редактирайте (схемата е в `schema.json`), после изпълнете `python scripts/validate.py`.
3. Напишете `widgets/<id>/index.js` (вижте `docs/widget-api.md`): `export function mount(container, api)` и `strings` на всичките осем езика.
4. Тествайте чистите функции в `test/widgets.test.mjs`, после изпълнете `npm test` и `node scripts/build.mjs`.
5. Отворете pull request с прегенерирания `index.html`.

## Правила

- Една дейност = един дескриптор (`data/widgets/<id>.json`) + едно приспособление (`widgets/<id>/index.js`) + тестове.
- Винаги цитирайте източник.
- Допринасяйте само материал, който можете законно да споделяте (без копиран текст, защитен с авторско право).
- Бъдете любезни: вижте Кодекса за поведение.

## Добавяне на дейност

1. Добавете `data/widgets/<id>.json` (започнете от `data/widgets/example.json`; схемата е в `schema.json`) и изпълнете `python scripts/validate.py`. `id`, името на файла, директорията под `widgets/` и `entry` трябва да съвпадат. Изброявайте възможно най-малко `permissions`, с които работи: `none`, `drawing`, `storage` или `download`; `camera` и `microphone` са запазени и се отхвърлят (вижте `docs/sandbox.md`).
2. Напишете `widgets/<id>/index.js` като ES модул (синтаксис ES2017, без импорти) с `export function mount(container, api)` и `export const strings` на всичките осем езика (вижте `docs/widget-api.md`). Без мрежа, без хранилище на браузъра, без `parent`, без `eval`, без HTML, построен от текст: `npm test` ги отказва, а строителят отказва `<!--`, `<script` и `</script` в изходния код.
3. Третирайте всяко съобщение от телефон като недоверено: проверявайте типове, обхвати и дължини на проектора, дръжте верните отговори и резултатите там и изпращайте на телефоните само онова, което им трябва. Промяна във формата на съобщение или в ограничение в `src/engine.mjs` означава повишаване на `PROTO` и обновяване на `docs/protocol.md` (тест сравнява таблицата му с кода).
4. Стилизирайте приспособлението в `widgets/<id>/style.css` със собствен префикс на класовете и променливите на темата. Запазете цели за докосване от поне 44 пиксела, видим фокус, етикет за всяка контрола и оповестявания на живо (`api.announce`) за онова, което се променя на екрана; проверете висок контраст и едър текст.
5. Напишете тестове в `test/widgets.test.mjs` за чистите функции, които експортирате, само с измислени данни, и изпълнете `npm test`.
6. Изпълнете `node scripts/build.mjs` и направете commit на прегенерираните `index.html`, `sw.js` и `app.json` заедно със `src/` и `widgets/`.
