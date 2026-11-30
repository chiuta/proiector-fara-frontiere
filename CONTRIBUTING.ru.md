# Как внести вклад — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · **Русский** · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последнее обновление: 2026-11-20

1. Сделайте форк этого репозитория.
2. Скопируйте `data/widgets/example.json` в `data/widgets/<id>.json` и отредактируйте его (схема в `schema.json`), затем выполните `python scripts/validate.py`.
3. Напишите `widgets/<id>/index.js` (см. `docs/widget-api.md`): `export function mount(container, api)` и `strings` на всех восьми языках.
4. Протестируйте чистые функции в `test/widgets.test.mjs`, затем выполните `npm test` и `node scripts/build.mjs`.
5. Откройте запрос на слияние с заново сгенерированным `index.html`.

## Правила

- Одно занятие = один дескриптор (`data/widgets/<id>.json`) + один виджет (`widgets/<id>/index.js`) + тесты.
- Всегда указывайте источник.
- Вносите только тот материал, которым вы вправе делиться по закону (никакого скопированного текста, защищённого авторским правом).
- Будьте доброжелательны: см. Кодекс поведения.

## Добавление занятия

1. Добавьте `data/widgets/<id>.json` (начните с `data/widgets/example.json`; схема в `schema.json`) и выполните `python scripts/validate.py`. `id`, имя файла, каталог в `widgets/` и `entry` должны совпадать. Перечислите как можно меньше `permissions`, при которых всё работает: `none`, `drawing`, `storage` или `download`; `camera` и `microphone` зарезервированы и отклоняются (см. `docs/sandbox.md`).
2. Напишите `widgets/<id>/index.js` как модуль ES (синтаксис ES2017, без импортов) с `export function mount(container, api)` и `export const strings` на всех восьми языках (см. `docs/widget-api.md`). Без сети, без хранилища браузера, без `parent`, без `eval`, без HTML, собираемого из текста: `npm test` отвергает их, а сборщик отвергает `<!--`, `<script` и `</script` в исходнике.
3. Считайте каждое сообщение с телефона недоверенным: проверяйте типы, диапазоны и длины на проекторе, храните правильные ответы и баллы там и отправляйте телефонам только то, что им нужно. Изменение формы сообщения или ограничения в `src/engine.mjs` означает повышение `PROTO` и обновление `docs/protocol.md` (тест сравнивает его таблицу с кодом).
4. Оформите виджет в `widgets/<id>/style.css` со своим префиксом классов и переменными темы. Сохраняйте области касания не менее 44 пикселей, видимый фокус, подпись для каждого элемента управления и живые объявления (`api.announce`) для того, что меняется на экране; проверьте высокую контрастность и крупный текст.
5. Напишите тесты в `test/widgets.test.mjs` для экспортируемых вами чистых функций, только на выдуманных данных, и выполните `npm test`.
6. Выполните `node scripts/build.mjs` и зафиксируйте заново сгенерированные `index.html`, `sw.js` и `app.json` вместе с `src/` и `widgets/`.
