# Değişiklik günlüğü

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Değişti
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde ya da depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir ya da yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler saklanmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Eklendi
- Projektör ve telefon sayfası: `node scripts/build.mjs` ile `src/` ve `widgets/` içinden derlenen tek bir `index.html` (`--check` bunu doğrular); paylaşılan ekran, denetimler ve telefon görünümü aynı dosyadadır.
- Kod alışverişiyle sunucusuz eşleştirme (QR kareleri, kodun fotoğrafı ya da yapıştırılmış metin), oturum başına en fazla 30 telefon; kilitlemek ya da açmak, bir telefonu çıkarmak, tam ekran göstermek, ekranı açık tutmak ve oturumu bitirmek için öğretmen denetimleri.
- Beş etkinlik: geri sayım sayacı, anket, sınav, yapışkan notlar ve beyaz tahta; uygulanabilen yerlerde CSV, metin ve PNG dışa aktarma ile.
- Widget API'si ve her etkinliğin korumalı alanlı bir çerçevede yalıtılması, `none`, `drawing`, `storage` ve `download` izinleriyle (`camera` ve `microphone` ayrılmıştır ve reddedilir): `docs/widget-api.md` ve `docs/sandbox.md`.
- Sınırlarıyla (telefonlar, adlar, ileti boyutları, hızlar, saklanan veriler) projektör–telefon protokolü, zayıf bağlantı geri geldiğinde yeniden eşitlenen bir oturum ve bir formül karakteriyle başlayan hücreleri etkisizleştiren CSV dışa aktarmaları: `docs/protocol.md`.
- JSON, düz metin ya da CSV olarak sınav dosyaları, toleranslı bir içe aktarıcıyla okunur ve `docs/quiz-format.md` içinde İngilizce ve Rumence belgelenmiştir; “Undava” biçimi iddia edilmez, çünkü hiçbir belirtim bulunamadı.
- Arayüz ve etkinlikler için sekiz dil, her aygıtta seçilen bir dil ve görünüm (açık, koyu, yüksek karşıtlık, büyük metin) ve klavye ile ekran okuyucu desteği.
- Testler: `npm test` (motor, protokol sınırları, sınav içe aktarıcı, widget'lar, çeviriler, PWA dosyaları, derleme ve belgeler), merkezde gerçek WebRTC bağlantıları, düşmanca bir widget ve düşmanca telefonlarla bir tarayıcı testi ve gerçek aygıtlar için bir denetim listesiyle `docs/compat.md`.
- README, CHANGELOG, CONTRIBUTING ve ISSUES_GOOD_FIRST bu sürüm için sekiz dilde, on ilk katkı için uygun sorunla yeniden yazıldı.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` dosyasından türetildi).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Değişti
- `data/widgets/example.json` artık bir şablon tanımlayıcıdır (`my-widget`, sekiz dilde çevirilerle); geri sayım sayacı tanımlayıcısı `poll`, `quiz`, `notes` ve `whiteboard` yanında `data/widgets/timer.json` dosyasına taşındı.
- `widgets/timer/index.js` artık gösterim taslağı yerine gerçek geri sayım sayacıdır.
- `schema.json`: `description` ve `i18n` zorunludur (İngilizce zorunludur, diğer yedi dil doğrulayıcı tarafından bildirilir), `id` ve `entry` sabit bir biçimi izlemelidir ve `permissions`, `none`, `drawing`, `storage` ve `download` değerlerinden birini ile üçünü arasında kabul eder; `camera` ve `microphone` artık kabul edilmez.
- `scripts/validate.py` ayrıca `id` değerinin dosya adına eşit olduğunu, `entry` öğesinin var olduğunu ve `mount` dışa aktardığını, ayrılmış izinlerin açık bir iletiyle reddedildiğini ve çevirilerin eksiksiz olduğunu denetler (bir uyarı ya da `--strict` ile bir hata).
- İş akışı Node.js 26 ile Ubuntu 26.04 üzerinde çalışır ve ayrıca testleri ve derleme denetimini çalıştırır.

## [0.1.0] - 2026-11-13

### Eklendi
- İlk iskelet: yapı, veri şeması ya da ilk örnekler, sekiz dilde katkı rehberleri.
