# Deñişiklikler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife endi toqtamaq yerine vaqtlıq hafıza içi saqlav ile başlay; malümat saife qapatılğanda saqlanmay.
- fff-kit 1.8.1: kiçik idare elementlerini 44 px'ge büyütken qılavuz endi saife bedeniniñ ve ata elementniñ kenişligini de ölçey, şuña köre töşmeler sırası ekrandan çıqa almay (büyütüv grupnı pek keñ yapacaq olsa, grupa tiyilmey).

## [0.2.0] - 2026-11-17

### Added
- Proyektor ve telefon saifesi: bir `index.html`, `node scripts/build.mjs` ile `src/` ve `widgets/`'ten qurulğan (`--check` onı tekşere), ortaq ekran, idare ve telefon körünişi aynı dosyede.
- Serversiz eşleştirüv kod almaşuvı ile (QR freymleri, kodnıñ fotosı yaki yapıştırılğan metin), bir seansta 30 telefonğa qadar; qulüplemek yaki açmaq, telefonnı çıqarmaq, tam ekran köstermek, ekranı açıq tutmaq ve seansnı bitirmek içün oqutıcı idareleri.
- Beş faaliyet: keri sayğıç, soraşuv, viktorina, yapışqan notlar ve taqta, qullanılğan yerde CSV, metin ve PNG ihracı ile.
- Vidjet API'si ve er faaliyetniñ qum qutusı freymde izolyatsiyası, `none`, `drawing`, `storage` ve `download` ruhsatlarınen (`camera` ve `microphone` ayırtılğan ve reddetile): `docs/widget-api.md` ve `docs/sandbox.md`.
- Çeklemeleri ile proyektor–telefon protokolı (telefonlar, adlar, mesaj büyüklikleri, tezlikler, saqlanğan malümat), zayıf bağlantı keri kelgende tekrar sinhronizatsiya olğan seans, ve formula işaretinen başlağan hücrelerni zararsızlaştırğan CSV ihraçları: `docs/protocol.md`.
- JSON, adiy metin yaki CSV olaraq viktorina dosyeleri, tolerantlı ithalçı ile oqulğan ve `docs/quiz-format.md` içinde ingilizce ve romence hüjjetlengen; “Undava” formatı da'va etilmey, çünki şartname tapılmadı.
- Interfeys ve faaliyetler içün sekiz til, er cihazda saylanğan til ve körünüş (yaruq, qara, yüksek qontrast, büyük metin), ve klaviatura ile ekran oquvcı desteği.
- Sınavlar: `npm test` (motor, protokol çeklemeleri, viktorina ithalçısı, vidjetler, tercimeler, PWA dosyeleri, qurma ve hüjjetler), hub'da aqiqiy WebRTC bağlantıları, düşmancıl vidjet ve düşmancıl telefonlar ile brauzer sınavı, ve aqiqiy cihazlar içün kontrol cedveli ile `docs/compat.md`.
- README, CHANGELOG, CONTRIBUTING ve ISSUES_GOOD_FIRST bu versiya içün sekiz tilde yañıdan yazıldı, on yahşı ilk issue ile.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilge tercime etildi.
- İngiliz, romen, fransız, italyan, ispan, portugal, alman ve macar tillerinde README: hal ve planlaştırılğan çevre bölükleri (`ISSUES_GOOD_FIRST.md`'den alınğan).
- Quralabile (PWA): `manifest.webmanifest`, `sw.js` ve ortaq qıt (`fff-kit/pwa`) tarafından yaratılğan işaretler; saife HTTPS üzerinden ilk ziyaretten soñra ofline çalışa.

### Changed
- `data/widgets/example.json` endi şablon tasviri (`my-widget`, sekiz tilde tercimeler ile); keri sayğıç tasviri `data/widgets/timer.json`'ğa köçti, `poll`, `quiz`, `notes` ve `whiteboard` yanına.
- `widgets/timer/index.js` endi tanıtım yer tutuvcısı degil, aqiqiy keri sayğıçtır.
- `schema.json`: `description` ve `i18n` mecburiy (ingilizce mecburiy, diger yedi tilni doğrulayıcı bildire), `id` ve `entry` qatı bir şekilni saqlamalı, ve `permissions` `none`, `drawing`, `storage` ve `download`'dan birini ilâ üçünü qabul ete; `camera` ve `microphone` endi qabul etilmey.
- `scripts/validate.py` ayrıca `id`'niñ dosye adına teñ olğanını, `entry`'niñ bar ve `mount` ihraç etkenini, ayırtılğan ruhsatlarnıñ añlaşıqlı mesajnen reddetilgenini, ve tercimeler tolu olğanını tekşere (ihtar, yaki `--strict` ile hata).
- Workflow Ubuntu 26.04'te Node.js 26 ile çalışa ve sınavlarnı ve qurma tekşerüvini de çalıştıra.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: qurulış, malümat şeması yaki ilk nümuneler, sekiz tilde iştirak qılavuzları.
