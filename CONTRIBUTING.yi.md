# בײַטראָגן — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · **ייִדיש** · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

ווערסיע: 0.2.1 · לעצטע אַקטואַליזירונג: 2026-11-20

1. פֿאָרקט דעם רעפּאָזיטאָריע.
2. קאָפּירט `data/widgets/example.json` צו `data/widgets/<id>.json` און רעדאַגירט עס (סכעמע אין `schema.json`), דערנאָך לאָזט לויפֿן `python scripts/validate.py`.
3. שרײַבט `widgets/<id>/index.js` (זעט `docs/widget-api.md`): `export function mount(container, api)` און `strings` אין אַלע אַכט שפּראַכן.
4. טעסט די פּשוטע פֿונקציעס אין `test/widgets.test.mjs`, דערנאָך לאָזט לויפֿן `npm test` און `node scripts/build.mjs`.
5. עפֿנט אַ pull request מיט דעם ווידער־גענערירטן `index.html`.

## כּללים

- איין אַקטיוויטעט = איין דעסקריפּטאָר (`data/widgets/<id>.json`) + איין widget (`widgets/<id>/index.js`) + טעסטן.
- ציטירט תּמיד אַ קוואַל.
- טראָגט בײַ נאָר מאַטעריאַל וואָס איר מעגט לעגאַל טיילן (קיין קאָפּירטער טעקסט אונטער קאָפּירעכט).
- זײַט גוט: זעט דעם פֿירונג־קאָדעקס.

## צוגעבן אַן אַקטיוויטעט

1. לייגט צו `data/widgets/<id>.json` (הייבט אָן פֿון `data/widgets/example.json`; סכעמע אין `schema.json`) און לאָזט לויפֿן `python scripts/validate.py`. דער `id`, דער טעקע־נאָמען, די טעקע אונטער `widgets/` און `entry` מוזן שטימען. רשימהט די ווייניקסטע `permissions` וואָס אַרבעטן: `none`, `drawing`, `storage` אָדער `download`; `camera` און `microphone` זענען רעזערווירט און אָפּגעוויזן (זעט `docs/sandbox.md`).
2. שרײַבט `widgets/<id>/index.js` ווי אַן ES־מאָדול (ES2017־סינטאַקס, קיין imports) מיט `export function mount(container, api)` און `export const strings` אין אַלע אַכט שפּראַכן (זעט `docs/widget-api.md`). קיין נעץ, קיין בראַוזער־שפּײַכלער, קיין `parent`, קיין `eval`, קיין HTML געבויט פֿון טעקסט: `npm test` ווײַזט זיי אָפּ, און דער בויער ווײַזט אָפּ `<!--`, `<script` און `</script` אין דעם קוואַל.
3. באַהאַנדלט יעדע מעלדונג פֿון אַ טעלעפֿאָן ווי נישט־פֿאַרטרויט: פּריפֿט טיפּן, ראַנגען און לענגעס אויפֿן פּראָיעקטאָר, האַלט ריכטיקע ענטפֿערס און סקאָרס דאָרט, און שיקט די טעלעפֿאָנען נאָר וואָס זיי דאַרפֿן. אַ ענדערונג פֿון אַ מעלדונג־פֿאָרעם אָדער פֿון אַ גרענעץ אין `src/engine.mjs` מיינט הייבן `PROTO` און דערהײַנטיקן `docs/protocol.md` (אַ טעסט פֿאַרגלײַכט זײַן טאַבעלע מיטן קאָד).
4. שטיילט דעם widget אין `widgets/<id>/style.css` מיט אַ קלאַס־פּרעפֿיקס פֿון אײַער אייגענעם און די טעמע־וואַריאַבלען. האַלט אָנרירן־ציִלן פֿון מינדסטנס 44 פּיקסעל, אַ זעבאַרן פֿאָקוס, אַ עטיקעט פֿאַר יעדן קאָנטראָל און לעבעדיקע אָנזאָגונגען (`api.announce`) פֿאַר וואָס ענדערט זיך אויפֿן עקראַן; פּריפֿט הויך־קאָנטראַסט און גרויסן טעקסט.
5. שרײַבט טעסטן אין `test/widgets.test.mjs` פֿאַר די פּשוטע פֿונקציעס וואָס איר עקספּאָרטירט, מיט אויסגעטראַכטע דאַטן בלויז, און לאָזט לויפֿן `npm test`.
6. לאָזט לויפֿן `node scripts/build.mjs` און קאָמיטירט די ווידער־גענערירטע `index.html`, `sw.js` און `app.json` צוזאַמען מיט `src/` און `widgets/`.
