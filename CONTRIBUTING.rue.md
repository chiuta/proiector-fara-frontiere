# Прінос — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Остатня актуалізація: 2026-11-20

1. Зробте fork того репозиторію.
2. Скопіруйте `data/widgets/example.json` до `data/widgets/<id>.json` і едітуйте го (схема у `schema.json`), потім пустіть `python scripts/validate.py`.
3. Напишіте `widgets/<id>/index.js` (видзте `docs/widget-api.md`): `export function mount(container, api)` і `strings` у вшыткых осмох языках.
4. Протестуйте чісты функції у `test/widgets.test.mjs`, потім пустіть `npm test` і `node scripts/build.mjs`.
5. Отворте pull request з наново ґенерованов `index.html`.

## Правила

- Єдна актівность = єден дескріптор (`data/widgets/<id>.json`) + єден відґет (`widgets/<id>/index.js`) + тесты.
- Все наведьте жрідло.
- Присперавайте лем матеріал, котры можете правно ділити (ніч скопірованого текст под авторскым правом).
- Будьте добры: видзте Кодекс поведіня.

## Додаваня актівности

1. Додайте `data/widgets/<id>.json` (початьте з `data/widgets/example.json`; схема у `schema.json`) і пустіть `python scripts/validate.py`. `id`, мено датотекы, фасцикла під `widgets/` і `entry` мусять сполочно сходити. Выпішіте найменше `permissions`, котры функціонують: `none`, `drawing`, `storage` або `download`; `camera` і `microphone` су резервованы і одмітаны (видзте `docs/sandbox.md`).
2. Напишіте `widgets/<id>/index.js` як модул ES (синтакса ES2017, без імпортів) з `export function mount(container, api)` і `export const strings` у вшыткых осмох языках (видзте `docs/widget-api.md`). Без мережі, без склада преберача, без `parent`, без `eval`, без HTML будованого з тексту: `npm test` їх одмітне, а builder одмітне `<!--`, `<script` і `</script` у жрідлі.
3. Уважайте кажде звіст з телефона за недовірене: провірте тыпы, розсягы і длужкы на проєктору, держте правы одповіді і скоры там, а телефонам пошліте лем тото, што потребують. Зміна формы звіста або ліміта у `src/engine.mjs` значі піднести `PROTO` і актуалізовати `docs/protocol.md` (тест порівнює єго табулю з кодом).
4. Стылізуйте відґет у `widgets/<id>/style.css` з властным префіксом клас і променливыма теми. Тримайте цілі дотыку найменше 44 пікселі, видный фокус, лабел про кажде кермованя і живы оголошіня (`api.announce`) про тото, што ся на екрані міня; провірте высокій контраст і великій текст.
5. Напишіте тесты у `test/widgets.test.mjs` про чісты функції, котры експортуєте, лем з выдуманыма даныма, і пустіть `npm test`.
6. Пустіть `node scripts/build.mjs` і закомітуйте наново ґенерованы `index.html`, `sw.js` і `app.json` разом зо `src/` і `widgets/`.
