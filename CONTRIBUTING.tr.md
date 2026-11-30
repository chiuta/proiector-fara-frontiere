# Katkıda bulunma — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. `data/widgets/example.json` dosyasını `data/widgets/<id>.json` olarak kopyalayın ve düzenleyin (şema `schema.json` içinde), sonra `python scripts/validate.py` çalıştırın.
3. `widgets/<id>/index.js` dosyasını yazın (bkz. `docs/widget-api.md`): `export function mount(container, api)` ve sekiz dilin hepsinde `strings`.
4. Saf işlevleri `test/widgets.test.mjs` içinde sınayın, sonra `npm test` ve `node scripts/build.mjs` çalıştırın.
5. Yeniden üretilmiş `index.html` ile bir çekme isteği (pull request) açın.

## Kurallar

- Bir etkinlik = bir tanımlayıcı (`data/widgets/<id>.json`) + bir widget (`widgets/<id>/index.js`) + testler.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz malzemeyi katkı olarak verin (telif hakkı korumalı metin kopyalamayın).
- Nazik olun: Davranış Kuralları'na bakın.

## Etkinlik ekleme

1. `data/widgets/<id>.json` dosyasını ekleyin (`data/widgets/example.json` ile başlayın; şema `schema.json` içinde) ve `python scripts/validate.py` çalıştırın. `id`, dosya adı, `widgets/` altındaki dizin ve `entry` uyuşmalıdır. İşe yarayan en az `permissions` değerini listeleyin: `none`, `drawing`, `storage` ya da `download`; `camera` ve `microphone` ayrılmıştır ve reddedilir (bkz. `docs/sandbox.md`).
2. `widgets/<id>/index.js` dosyasını bir ES modülü olarak yazın (ES2017 sözdizimi, içe aktarma yok); `export function mount(container, api)` ve sekiz dilin hepsinde `export const strings` ile (bkz. `docs/widget-api.md`). Ağ yok, tarayıcı depolaması yok, `parent` yok, `eval` yok, metinden üretilmiş HTML yok: `npm test` bunları reddeder ve derleyici kaynakta `<!--`, `<script` ve `</script` öğelerini reddeder.
3. Bir telefondan gelen her iletiye güvenilmez gözüyle bakın: türleri, aralıkları ve uzunlukları projektörde denetleyin, doğru yanıtları ve puanları orada tutun ve telefonlara yalnızca ihtiyaç duyduklarını gönderin. Bir ileti şeklinde ya da `src/engine.mjs` içindeki bir sınırda yapılan değişiklik `PROTO` değerinin artırılması ve `docs/protocol.md` dosyasının güncellenmesi anlamına gelir (bir test onun tablosunu kodla karşılaştırır).
4. Widget'ı `widgets/<id>/style.css` içinde kendi sınıf önekinizle ve tema değişkenleriyle biçimlendirin. En az 44 piksellik dokunma hedefleri, görünür bir odak, her denetim için bir etiket ve ekranda değişenler için canlı duyurular (`api.announce`) sağlayın; yüksek karşıtlığı ve büyük metni denetleyin.
5. Dışa aktardığınız saf işlevler için yalnızca uydurma verilerle `test/widgets.test.mjs` içinde testler yazın ve `npm test` çalıştırın.
6. `node scripts/build.mjs` çalıştırın ve yeniden üretilmiş `index.html`, `sw.js` ve `app.json` dosyalarını `src/` ve `widgets/` ile birlikte commit edin.
