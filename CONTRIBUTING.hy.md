# Մասնակցություն — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · **Հայերեն** · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Տարբերակ. 0.2.1 · Վերջին թարմացում. 2026-11-20

1. Fork արեք այս պահոցը։
2. Պատճենեք `data/widgets/example.json`-ը `data/widgets/<id>.json`-ի մեջ և խմբագրեք այն (սխեման՝ `schema.json`-ում), ապա գործարկեք `python scripts/validate.py`։
3. Գրեք `widgets/<id>/index.js` (տես `docs/widget-api.md`)՝ `export function mount(container, api)` և `strings` բոլոր ութ լեզուներով։
4. Փորձարկեք մաքուր ֆունկցիաները `test/widgets.test.mjs`-ում, ապա գործարկեք `npm test` և `node scripts/build.mjs`։
5. Բացեք pull request վերստեղծված `index.html`-ով։

## Կանոններ

- Մեկ գործունեություն = մեկ նկարագրիչ (`data/widgets/<id>.json`) + մեկ վիջետ (`widgets/<id>/index.js`) + թեստեր։
- Միշտ նշեք աղբյուր։
- Ներդրեք միայն այն նյութը, որը կարող եք օրինական կերպով կիսել (առանց պատճենված հեղինակային իրավունքով պաշտպանված տեքստի)։
- Եղեք բարի. տես Վարքագծի կանոնագիրքը։

## Գործունեության ավելացում

1. Ավելացրեք `data/widgets/<id>.json` (սկսեք `data/widgets/example.json`-ից. սխեման՝ `schema.json`-ում) և գործարկեք `python scripts/validate.py`։ `id`-ն, ֆայլի անունը, `widgets/`-ի տակ գտնվող թղթապանակը և `entry`-ն պետք է համաձայնեն։ Թվարկեք ամենաքիչ `permissions`, որոնք աշխատում են. `none`, `drawing`, `storage` կամ `download`. `camera`-ն և `microphone`-ը վերապահված են և մերժվում են (տես `docs/sandbox.md`)։
2. Գրեք `widgets/<id>/index.js`-ը որպես ES մոդուլ (ES2017 շարահյուսություն, առանց import-ների)՝ `export function mount(container, api)` և `export const strings` բոլոր ութ լեզուներով (տես `docs/widget-api.md`)։ Ոչ ցանց, ոչ զննիչի պահեստ, ոչ `parent`, ոչ `eval`, ոչ տեքստից կառուցված HTML. `npm test`-ը մերժում է դրանք, իսկ կառուցիչը մերժում է `<!--`, `<script` և `</script` աղբյուրում։
3. Հեռախոսից ստացվող յուրաքանչյուր հաղորդագրություն համարեք անվստահելի. ստուգեք տեսակները, միջակայքերը և երկարությունները պրոյեկտորի վրա, ճիշտ պատասխաններն ու միավորները պահեք այնտեղ, և հեռախոսներին ուղարկեք միայն այն, ինչ նրանց պետք է։ `src/engine.mjs`-ում հաղորդագրության ձևի կամ սահմանի փոփոխությունը նշանակում է բարձրացնել `PROTO`-ն և թարմացնել `docs/protocol.md`-ը (թեստը համեմատում է նրա աղյուսակը կոդի հետ)։
4. Ոճավորեք վիջետը `widgets/<id>/style.css`-ում՝ սեփական դասի նախածանցով և թեմայի փոփոխականներով։ Պահեք հպման թիրախները առնվազն 44 պիքսել, տեսանելի կենտրոնացում, պիտակ յուրաքանչյուր կառավարի համար և կենդանի հայտարարություններ (`api.announce`) էկրանին փոխվող բանի համար. ստուգեք բարձր կոնտրաստը և մեծ տեքստը։
5. Գրեք թեստեր `test/widgets.test.mjs`-ում ձեր արտահանած մաքուր ֆունկցիաների համար՝ միայն հորինված տվյալներով, և գործարկեք `npm test`։
6. Գործարկեք `node scripts/build.mjs` և commit արեք վերստեղծված `index.html`-ը, `sw.js`-ը և `app.json`-ը `src/`-ի և `widgets/`-ի հետ միասին։
