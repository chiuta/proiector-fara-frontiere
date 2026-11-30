# Участь у проєкті — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · **Українська** · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Останнє оновлення: 2026-11-20

1. Зробіть форк цього репозиторію.
2. Скопіюйте `data/widgets/example.json` до `data/widgets/<id>.json` і відредагуйте його (схема в `schema.json`), потім запустіть `python scripts/validate.py`.
3. Напишіть `widgets/<id>/index.js` (див. `docs/widget-api.md`): `export function mount(container, api)` і `strings` усіма вісьмома мовами.
4. Протестуйте чисті функції в `test/widgets.test.mjs`, потім запустіть `npm test` і `node scripts/build.mjs`.
5. Відкрийте pull request із заново згенерованим `index.html`.

## Правила

- Одна активність = один дескриптор (`data/widgets/<id>.json`) + один віджет (`widgets/<id>/index.js`) + тести.
- Завжди вказуйте джерело.
- Вносьте лише матеріал, яким ви можете законно ділитися (без скопійованого тексту, захищеного авторським правом).
- Будьте привітні: див. Кодекс поведінки.

## Додавання активності

1. Додайте `data/widgets/<id>.json` (почніть із `data/widgets/example.json`; схема в `schema.json`) і запустіть `python scripts/validate.py`. `id`, назва файлу, тека в `widgets/` та `entry` повинні збігатися. Перелічуйте якомога менше `permissions`, з якими це працює: `none`, `drawing`, `storage` або `download`; `camera` і `microphone` зарезервовані й відхиляються (див. `docs/sandbox.md`).
2. Напишіть `widgets/<id>/index.js` як модуль ES (синтаксис ES2017, без імпортів) з `export function mount(container, api)` і `export const strings` усіма вісьмома мовами (див. `docs/widget-api.md`). Ніякої мережі, ніякого сховища браузера, ніякого `parent`, ніякого `eval`, ніякого HTML, збудованого з тексту: `npm test` їх відхиляє, а збирач відхиляє `<!--`, `<script` і `</script` у вихідному коді.
3. Вважайте кожне повідомлення з телефону недовіреним: перевіряйте типи, діапазони та довжини на проєкторі, тримайте правильні відповіді й оцінки там і надсилайте телефонам лише те, що їм потрібно. Зміна форми повідомлення чи ліміту в `src/engine.mjs` означає підвищення `PROTO` та оновлення `docs/protocol.md` (тест порівнює його таблицю з кодом).
4. Оформте віджет у `widgets/<id>/style.css` з власним префіксом класів і змінними теми. Тримайте сенсорні цілі щонайменше 44 пікселі, видимий фокус, мітку для кожного елемента керування та живі оголошення (`api.announce`) для того, що змінюється на екрані; перевірте високий контраст і великий текст.
5. Напишіть тести в `test/widgets.test.mjs` для чистих функцій, які ви експортуєте, лише з вигаданими даними, і запустіть `npm test`.
6. Запустіть `node scripts/build.mjs` і закомітьте заново згенеровані `index.html`, `sw.js` і `app.json` разом із `src/` і `widgets/`.
