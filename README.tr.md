# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 22 Kasım 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Sınıftaki telefonları yerel WebRTC üzerinden ortak bir ekrana dönüştürün — sunucusuz, eklenti widget'larıyla.

Trade-free (ticarete konu olmayan): izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: projektör sayfası ve beş etkinlik (zamanlayıcı, anket, sınav, yapışkan notlar, beyaz tahta) tek bir `index.html` içinde çalışır: öğretmenin cihazında açın, telefonları QR veya metin koduyla ekleyin; sunucu ve hesap gerekmez. Etkinlikler yalıtılmış çerçevelerde çalışır. Test edilmemiş olanlar (gerçek telefonlar, Chromium dışındaki tarayıcılar, gerçek Wi-Fi) aşağıda ve `docs/compat.md` içinde listelenmiştir.

## Ne yapar

- Tek sayfada iki rol: projektörde (ortak ekranı gösterir ve etkinlikleri yönetir) ve telefon olarak (katılır ve etkinliğe iştirak eder). Bir oturum en fazla 30 telefon alır.
- Sunucusuz eşleştirme: her telefon projektörle bir kod alışverişi yoluyla eşleştirilir; kod QR kareleri, kodun fotoğrafı veya yapıştırılmış metin olarak iletilir; hesap yok, sinyalleşme sunucusu yok, izleme yok. Varsayılan olarak hiçbir şey yerel ağdan çıkmaz.
- Beş etkinlik: geri sayım zamanlayıcısı; canlı çubuklu ve sonucun CSV dosyasını veren anket; doğru cevabın açıklanana kadar projektörde kaldığı sınav (soru dosyaları JSON, düz metin veya CSV olarak, hız bonusu, skor tablosu, puanların CSV dosyası, cihazda saklanan en fazla beş set); her telefondan gelen yapışkan notlar ve metin dışa aktarımı; her telefona ayrı bir renk veren ve PNG olarak dışa aktaran beyaz tahta.
- Öğretmen kontrolleri: bir telefonu veya hepsini kilitle ya da kilidini aç, telefonu çıkar, tam ekran, ekranı açık tut, oturumu bitir. Bağlantısı kopup geri gelen telefon adını ve rengini geri alır.
- Her cihazın kendi dili (sekiz) ve kendi görünümü vardır: açık veya koyu, yüksek kontrast, büyük metin.
- Bir widget API'si ve belgelenmiş bir izin modeli (`docs/widget-api.md`, `docs/sandbox.md`): yeni bir etkinlik, `data/widgets/` içinde bir tanımlayıcı ve `widgets/` içinde bir betikten ibarettir.
- Klavye ve ekran okuyucu desteği, büyük dokunma hedefleri, dar telefon ekranları için bir yerleşim; izleme yok, hesap yok, çevrimdışı çalışır.
- Uygulama olarak yüklenebilir ve HTTPS üzerinden sunulduğunda ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında, yükleme olmadan aynı şekilde çalışır.

## Nasıl çalışır

- `node scripts/build.mjs`, tek `index.html` dosyasını `src/` (saf mantık için `engine.mjs`, arayüz için `ui.js`, çerçevenin içinde çalışan kod için `sandbox.js`, `i18n.mjs`, `app.css`, `sandbox.css`) ve `widgets/` içeriğinden derler; `--check`, sayfanın kaynaklarla eşleştiğini, her widget'ın özeti (hash) dahil, doğrular.
- Projektör yetkili taraftır: telefon istek gönderir, projektör ise herhangi bir şeyi kullanmadan önce protokol sürümünü, adları, widget kimliklerini, ileti boyutlarını, hızları ve izinleri denetler (`docs/protocol.md`). Oylar, cevaplar ve puanlar projektörde kalır.
- Her etkinlik `<iframe sandbox="allow-scripts" srcdoc>` içinde çalışır: origin yok, `default-src 'none'` politikası, tek bir özel ileti kanalı ve yalnızca tanımlayıcısında listelenen izinler; sayfanın kendisi hiçbir ağ isteğine izin vermez (`docs/sandbox.md`).
- Telefonlar ve projektör, elle eşleştirilen WebRTC veri kanalları (QR kareleri veya yapıştırılmış metin) üzerinden konuşur; hiçbir şey sunucudan geçmez ve bir STUN sunucusu girmediğiniz sürece hiçbir istek yerel ağdan çıkmaz.
- `npm test`; motoru, protokol sınırlarını, sınav içe aktarıcısını, widget'ları, arayüzün ve widget'ların çevirilerini, PWA dosyalarını ve belgeleri denetler; hub'ın tarayıcı testi (`tests/proiector.test.mjs`) sayfayı gerçek Chromium tarayıcılarında, gerçek WebRTC bağlantıları, düşmanca bir widget ve düşmanca telefonlarla açar. Geliştirme için Node.js 24 veya daha yenisi gerekir; sayfanın kendisi ES2017 ve WebRTC veri kanalları olan bir tarayıcı ister.
- `manifest.webmanifest`, `sw.js` ve simgeler, ortak kit (`src/app.json` içindeki `pwa`) aracılığıyla `node scripts/build.mjs` tarafından üretilir; `--check` bunları da doğrular ve `npm test`, manifestin, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Sınırlar

- Alfa: hiçbir gerçek telefon veya tablet ve Chromium dışında hiçbir tarayıcı bunu çalıştırmadı; her şey tek bir makinede gerçek WebRTC bağlantılarıyla Chromium'da test edildi (`docs/compat.md`).
- Varsayılan olarak eşleştirme yalnızca aynı yerel ağda çalışır. Girdiğiniz bir STUN sunucusu bunu ağlar arası mümkün kılabilir (burada denenmedi), ancak aktarıcı (TURN) yoktur; bu nedenle cihazları yalıtan misafir Wi-Fi, VPN'ler ve birçok okul, kurum ve mobil ağ yine de engelleyebilir. Her telefonun kendi kod alışverişi gerekir, bu yüzden bir sınıfın tamamını eklemek birkaç dakika sürer.
- Eşleştirme, her cihazın IP adresini diğerine gösterir (iletişim kutusu önce sorar). Kanal şifrelidir, ancak diğer cihazın kimliği doğrulanmaz: yalnızca kendi odanızda eşleştirin.
- Sandbox, düşmanca bir etkinliğin kendi çerçevesini (bazı tarayıcılarda tüm sekmeyi) dondurmasını engellemez ve bir etkinlik özel kanalını sınırlarına kadar kullanabilir. Yalnızca kaynağını okuduğunuz etkinlikleri ekleyin (`docs/sandbox.md`).
- Sınav; JSON, düz metin ve CSV dosyalarını okur. İlk planda istenen “Undava” biçimi hiçbir yerde belgelenmiş olarak bulunamadı ve gerçek Undava dosyalarıyla denenmedi (`docs/quiz-format.md`).
- Oturumlar arasında bir cihaz yalnızca kendi ayarlarını (ad, yüksek kontrast, büyük metin) ve kaydetmeyi seçtiğiniz sınav setlerini saklar; sonuçlar, notlar ve çizimler indirilmedikçe saklanmaz. Sayfayı yeniden yükleyen bir projektör oturumu sonlandırır ve telefonların yeniden eşleşmesi gerekir.
- Bir oturum en fazla 30 telefon alır, bunu motor zorunlu kılar; tarayıcı testlerinde en fazla üç gerçek bağlantı kullanıldı.
- Arayüz ve etkinlikler sekiz dilde mevcuttur; Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca olanlar yazılımla çevrilmiştir ve ana dili konuşanlar tarafından gözden geçirilmemiştir.

## 5 dakikada katkıda bulunun

1. Bu depoyu çatallayın (fork).
2. `data/widgets/example.json` dosyasını `data/widgets/<id>.json` olarak kopyalayıp düzenleyin (şema `schema.json` içinde), ardından `python scripts/validate.py` çalıştırın.
3. `widgets/<id>/index.js` dosyasını yazın (bkz. `docs/widget-api.md`): `export function mount(container, api)` ve sekiz dilin hepsinde `strings`.
4. Saf işlevleri `test/widgets.test.mjs` içinde test edin, ardından `npm test` ve `node scripts/build.mjs` çalıştırın.
5. Yeniden üretilmiş `index.html` ile bir çekme isteği (pull request) açın.

## İyi ilk görevler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Katkı verileri: kaynağını belirtin; dosya aksini söylemedikçe aynı lisansla yayımlanır.

## Destek

Bu proje işinize yarıyorsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Çekme isteğinizde `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
