# İlk katkı için uygun sorunlar

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · **Türkçe** · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Tüm akışı gerçek bir iPhone'da (Safari) ve gerçek bir Android telefonda (Chrome) `docs/compat.md` içindeki denetim listesiyle sınayın ve satırlarınızı tablosuna ekleyin
- [ ] Eşleştirmeyi bir ev ağında, aygıtları yalıtan bir okul ya da misafir Wi-Fi ağında ve bir mobil erişim noktasında deneyin; neyin çalıştığını ve tam hata iletilerini `docs/compat.md` içine kaydedin
- [ ] Gerçek bir Undava sınav dosyası (ya da yayımlanmış belirtimi) edinin ve sınav içe aktarıcısının onu okumasını sağlayın; bir test ve `docs/quiz-format.md` içinde bir notla
- [ ] Bir “el kaldır” widget'ı ekleyin: telefonlar sıraya girer, projektör sırayı gösterir ve öğretmenin bir sonrakini çağırmasını sağlar (izin `none`)
- [ ] Bir çıkış bileti widget'ı ekleyin: her telefon bir yüz ya da 1 ile 5 arasında bir sayı seçer ve kısa bir yorum ekleyebilir; projektör toplamları ve yorumları gösterir, CSV dışa aktarmasıyla
- [ ] Bir grup oluşturucu widget'ı ekleyin: projektör bağlı telefonları seçilen büyüklükte gruplara böler, yeniden karıştırma düğmesiyle ve her telefona grubu gösterilir
- [ ] Sınav: her telefonun her soruya verdiği yanıtı içeren ikinci bir CSV ekleyin; böylece öğretmen kimin neyi yanlış yaptığını görebilir
- [ ] Sayfayı bir ekran okuyucuyla (NVDA ya da VoiceOver) ve yalnızca klavyeyle denetleyin, duyurulmayan ya da erişilemeyen şeyleri düzeltin ve sonucu `docs/compat.md` içine kaydedin
- [ ] Arayüzün ve widget'ların makine tarafından yazılmış çevirilerini (fr, de, es, it, pt, hu) gözden geçirin ve ana dili konuşan birinin söylemeyeceği şeyleri düzeltin
- [ ] Merkezin tarayıcı testini (`tests/proiector.test.mjs`) aynı anda çizim yapan on ya da daha fazla benzetilmiş telefona genişletin ve projektörün ne kadar duyarlı kaldığını bildirin

Hepsini `scripts/create_issues.sh` ile GitHub'da oluşturun (`gh` CLI gerekir).
