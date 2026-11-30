# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.2.1 · Soñki yañartuv: 2026 senesi qasım 22

🌐 https://proiector-fara-frontiere.chiuta.ro

> Sınıftaki telefonlarnı yerli WebRTC vasıtasınen ortaq ekranğa çevirigiz — serversiz, plugin widget'larnen.

Trade-free (ticaretsiz): közetüv yoq, reklama yoq, hesap yoq, offline çalışa.

## Vaziyet

Alfa, qullanmağa yarar: proyektor sayfası ve beş faaliyet (zamanlayıcı, anket, viktorina, yapışqan notlar, tahta) bir `index.html` içinde çalışa: onı muallimniñ cihazında açıñız, telefonlarnı QR yaki metin kodu ile ekleñiz, serversiz ve hesapsız. Faaliyetler ayrı çerçivelerde çalışa. Sınalmağan şeyler (kerçek telefonlar, Chromium'dan başqa brauzerler, kerçek Wi-Fi) aşağıda ve `docs/compat.md` içinde köstererilgen.

## Ne yapa

- Bir sayfada eki rol: proyektorda (ortaq ekrannı köstere ve faaliyetlerni idare ete) ve telefon olaraq (qoşula ve iştirak ete). Bir oturım 30 telefonğa qadar sığdıra.
- Serversiz eşleştirüv: er telefon proyektornen kod almaşuv yolu ile eşleştirile — QR kadrları, kodnıñ fotoğrafı yaki yapıştırılğan metin olaraq; hesap yoq, sinyal serveri yoq, közetüv yoq. Ögünden ayarlanğanı boyunca, hiç bir şey yerli tarmaqtan çıqmay.
- Beş faaliyet: kerige sayğan zamanlayıcı; canlı çubuqlar ve netice CSV'si olğan anket; doğru cevap açılğanğa qadar proyektorda qalğan viktorina (sual dosyaları JSON, oddiy metin yaki CSV olaraq, tezlik bonusı, netice cedveli, ballar CSV'si, cihazda saqlanğan beşke qadar küme); er telefondan yapışqan notlar ve metin ihracı; er telefon içün ayrı reñk ve PNG ihracı olğan tahta.
- Muallim idaresi: bir telefonnı yaki episini qulüplemek yaki açmaq, telefonnı çıqarmaq, tam ekran, ekranını açıq tutmaq, oturımnı bitirmek. Bağlantısı üzülip qaytqan telefon adını ve reñgini qaytarıp ala.
- Er cihaznıñ öz tili (sekiz) ve öz körünişi bar: açıq yaki qara, yüksek kontrast, büyük metin.
- Widget API'si ve belgelengen izin modeli (`docs/widget-api.md`, `docs/sandbox.md`): yañı faaliyet — `data/widgets/` içinde bir tasvirleyici ve `widgets/` içinde bir skript.
- Klaviatura ve ekran oqucı desteği, büyük tokunuv nişanları, dar telefon ekranları içün yerleşim; közetüv yoq, hesap yoq, offline çalışa.
- Ilova olaraq qurulabile ve HTTPS üzerinden berilgen zaman ilk ziyaretten soñra offline mevcut (service worker sayfanı saqlay; başqa hiç bir şey saqlanmay yaki yollanmay). Yüklenip alınğan dosyadan açılğanda, qurmasız, ep aynı çalışa.

## Nasıl çalışa

- `node scripts/build.mjs` yekâne `index.html`'ni `src/` (sade mantıq içün `engine.mjs`, arayüz içün `ui.js`, çerçive içinde çalışqan kod içün `sandbox.js`, `i18n.mjs`, `app.css`, `sandbox.css`) ve `widgets/` içinden cıya; `--check` sayfanıñ menbalarğa uyğunlığını, er widget'nıñ hash'ı ile birlikte, tekşere.
- Proyektor — vekâletli taraf: telefon istek yollay, proyektor ise bir şeyni qullanmazdan evel protokol versiyasını, adlarnı, widget kimliklerini, mesaj büyüklüklerini, tezliklerni ve izinlerni tekşere (`docs/protocol.md`). Sesler, cevaplar ve ballar proyektorda qala.
- Er faaliyet `<iframe sandbox="allow-scripts" srcdoc>` içinde çalışa: origin yoq, `default-src 'none'` siyaseti, bir hususiy mesaj kanalı ve yalıñız tasvirleyicisinde yazılğan izinler; sayfanıñ özü hiç bir tarmaq talebine izin bermey (`docs/sandbox.md`).
- Telefonlar ve proyektor qol ile eşleştirilgen WebRTC veri kanalları (QR kadrları yaki yapıştırılğan metin) vasıtasınen laflaşa; hiç bir şey serverden keçmey ve STUN serveri kirsetmegeniñizde hiç bir talep yerli tarmaqtan çıqmay.
- `npm test` motorını, protokol sıñırlarını, viktorina içeri alıcısını, widget'larnı, arayüz ve widget'larnıñ tercimelerini, PWA dosyalarını ve belgelerni tekşere; hub'nıñ brauzer sınavı (`tests/proiector.test.mjs`) sayfanı kerçek Chromium brauzerlerinde, kerçek WebRTC bağlantıları, düşmanlıq widget'ı ve düşmanlıq telefonları ile aça. İnkişaf içün Node.js 24 yaki yañısı kerek; sayfanıñ özü ES2017 ve WebRTC veri kanalları olğan brauzer talap ete.
- `manifest.webmanifest`, `sw.js` ve ikonlar ortaq küme (`src/app.json` içinde `pwa`) vasıtasınen `node scripts/build.mjs` tarafından yaratıla; `--check` olarnı da tekşere ve `npm test` manifestniñ, service worker versiyasınıñ ve CSP'niñ sayfağa uyğun olğanını tekşere.

## Sıñırlar

- Alfa: hiç bir kerçek telefon yaki planşet ve Chromium'dan başqa hiç bir brauzer onı çalıştırmadı; er şey bir makinede kerçek WebRTC bağlantıları ile Chromium'da sınaldı (`docs/compat.md`).
- Ögünden ayarlanğanı boyunca, eşleştirüv yalıñız aynı yerli tarmaqta çalışa. Kirsetken STUN serveriñiz onı tarmaqlar arasında mümkün ete bilir (bunda sınalmadı), amma röle (TURN) yoq, onıñ içün cihazlarnı ayıran qonaq Wi-Fi, VPN'ler ve çoq mektep, kurumsal ve mobil tarmaqlar yine de onı toqtata bile. Er telefon öz kod almaşuvını talap ete, onıñ içün bütün sınıfnı eklemek bir qaç daqqa ala.
- Eşleştirüv er cihaznıñ IP adresini diger cihazğa köstere (diyalog evel soray). Kanal şifrelengen, amma diger cihaznıñ kimligi tasdıqlanmay: yalıñız öz odañızda eşleştiriñiz.
- Sandbox düşmanlıq faaliyetniñ öz çerçivesini (bazı brauzerlerde bütün sekmeni) donduruvını toqtatmay ve faaliyet hususiy kanalını onıñ sıñırlarına qadar qullana bile. Yalıñız menba kodunı oquğan faaliyetlerni ekleñiz (`docs/sandbox.md`).
- Viktorina JSON, oddiy metin ve CSV dosyalarını oqula. Birinci planda istelgen “Undava” formatı hiç bir yerde belgelengen olaraq tapılmadı ve kerçek Undava dosyaları ile sınalmadı (`docs/quiz-format.md`).
- Oturımlar arasında cihaz yalıñız öz ayarlarını (ad, yüksek kontrast, büyük metin) ve saqlamağa saylağan viktorina kümelerini saqlay; netice, not ve resimler endirilmegen sürece saqlanmay. Sayfanı yañıdan yükleygen proyektor oturımnı bitire ve telefonlar yañıdan eşleşmeli.
- Bir oturım 30 telefonğa qadar sığdıra, bunı motor mecbur ete; brauzer sınavlarında eñ çoq üç kerçek bağlantı qullanıldı.
- Arayüz ve faaliyetler sekiz tilde bar; fransuzca, italyanca, ispanca, portugalca, almanca ve macarca olğanları yazılım ile tercime etilgen ve ana tilinde laflaşqanlar tarafından közden keçirilmegen.

## 5 daqqada iştirak etiñiz

1. Bu repozitoriyni fork etiñiz.
2. `data/widgets/example.json` dosyasını `data/widgets/<id>.json` olaraq kopiyalañız ve tüzetiñiz (şema `schema.json` içinde), soñra `python scripts/validate.py` çalıştırıñız.
3. `widgets/<id>/index.js` yazıñız (bax `docs/widget-api.md`): `export function mount(container, api)` ve sekiz tilniñ episinde `strings`.
4. Sade funksiyalarnı `test/widgets.test.mjs` içinde sınañız, soñra `npm test` ve `node scripts/build.mjs` çalıştırıñız.
5. Yañıdan yaratılğan `index.html` ile pull request açıñız.

## Yahşı ilk işler

Azır işler içün `ISSUES_GOOD_FIRST.md` dosyasına bakıñız.

## Lisenziya

Kod: MIT. Qoşulğan malümat: menbasını kösteriñiz; dosya başqa türlü demese, aynı lisenziya altında çıqarıla.

## Destek

Bu proyekt faydalı olsa, [maña bir qave alıp bere bilesiñiz](https://buymeacoffee.com/echo.of.the.strings).

## Iştirakçiler

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'iñizde `@all-contributors please add @you for data` yazıp özüñizni ekleñiz.
