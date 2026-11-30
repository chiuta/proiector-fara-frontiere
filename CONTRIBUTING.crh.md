# İştirak — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañılanuv: 2026-11-20

1. Bu depositoriyni fork et.
2. `data/widgets/example.json`'nı `data/widgets/<id>.json`'ğa köçür ve tüzet (şema `schema.json` içinde), soñra `python scripts/validate.py` çalıştır.
3. `widgets/<id>/index.js` yaz (`docs/widget-api.md`'ge baq): `export function mount(container, api)` ve sekiz tilde `strings`.
4. Sade funktsiyalarnı `test/widgets.test.mjs` içinde sına, soñra `npm test` ve `node scripts/build.mjs` çalıştır.
5. Tekrar yaratılğan `index.html` ile pull request aç.

## Qaideler

- Bir faaliyet = bir tasvir (`data/widgets/<id>.json`) + bir vidjet (`widgets/<id>/index.js`) + sınavlar.
- Daima bir çeşme keltir.
- Yalıñız qanunen paylaşqanıñıznı iştirak ettiriñiz (köçürilgen avtor aqqı bar metin yoq).
- Meraametli ol: Code of Conduct'ke baq.

## Faaliyet qoşmaq

1. `data/widgets/<id>.json` qoş (`data/widgets/example.json`'dan başla; şema `schema.json` içinde) ve `python scripts/validate.py` çalıştır. `id`, dosye adı, `widgets/` altındaki papka ve `entry` uyğun kelmeli. Çalışqan eñ az `permissions`'nı yaz: `none`, `drawing`, `storage` yaki `download`; `camera` ve `microphone` ayırtılğan ve reddetile (`docs/sandbox.md`'ge baq).
2. `widgets/<id>/index.js`'ni ES moduli olaraq yaz (ES2017 sintaksisi, import yoq), `export function mount(container, api)` ve sekiz tilde `export const strings` ile (`docs/widget-api.md`'ge baq). Ağ yoq, brauzer saqlavı yoq, `parent` yoq, `eval` yoq, metinden qurulğan HTML yoq: `npm test` olarnı reddete, ve qurıcı çeşmede `<!--`, `<script` ve `</script`'ni reddete.
3. Telefondan kelgen er mesajnı ışanılmaz say: türlerni, aralıqlarnı ve uzunlıqlarnı proyektorda tekşer, doğru cevaplarnı ve skorlarnı orada tut, ve telefonlarğa yalıñız kerek olğanını yolla. Mesaj şeklinde yaki `src/engine.mjs` içinde çekte bir deñişiklik `PROTO`'nı kötermek ve `docs/protocol.md`'ni yañılamaq demek (sınav onıñ cedvelini kod ile qıyaslay).
4. Vidjetni `widgets/<id>/style.css` içinde öz sınıf ön-ekiñiz ve tema deñişkenleri ile stilize et. Eñ az 44 piksellik dokunuv maqsatlarını, körünür fokusnı, er idare elementi içün yaftanı ve ekranda deñişken şeyler içün canlı bildirüvlerni (`api.announce`) saqla; yüksek qontrastnı ve büyük metinni tekşer.
5. Ihraç etken sade funktsiyalar içün `test/widgets.test.mjs` içinde sınavlar yaz, yalıñız uydurulğan malümat ile, ve `npm test` çalıştır.
6. `node scripts/build.mjs` çalıştır ve tekrar yaratılğan `index.html`, `sw.js` ve `app.json`'nı `src/` ve `widgets/` ile bille commit et.
