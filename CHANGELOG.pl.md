# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Zmieniono
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają błąd lub nie istnieją), strona startuje teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Dodano
- Strona projektora i telefonów: jeden `index.html`, budowany z `src/` i `widgets/` przez `node scripts/build.mjs` (`--check` go weryfikuje), z wspólnym ekranem, kontrolkami i widokiem telefonu w tym samym pliku.
- Parowanie bez serwera przez wymianę kodów (ramki QR, zdjęcie kodu lub wklejony tekst), do 30 telefonów na sesję; sterowanie nauczyciela: blokowanie lub odblokowywanie, usuwanie telefonu, pełny ekran, utrzymywanie ekranu włączonego i kończenie sesji.
- Pięć aktywności: minutnik odliczający, ankieta, quiz, karteczki samoprzylepne i tablica, z eksportem CSV, tekstowym i PNG tam, gdzie mają zastosowanie.
- API widżetów i izolacja każdej aktywności w ramce w piaskownicy, z uprawnieniami `none`, `drawing`, `storage` i `download` (`camera` i `microphone` są zarezerwowane i odrzucane): `docs/widget-api.md` i `docs/sandbox.md`.
- Protokół projektor–telefon z jego limitami (telefony, nazwy, rozmiary komunikatów, częstości, przechowywane dane), sesja, która synchronizuje się ponownie po powrocie słabego połączenia, oraz eksporty CSV neutralizujące komórki zaczynające się od znaku formuły: `docs/protocol.md`.
- Pliki quizów jako JSON, zwykły tekst lub CSV, czytane przez tolerancyjny importer i udokumentowane po angielsku i rumuńsku w `docs/quiz-format.md`; formatu „Undava" nie deklarujemy, ponieważ nie znaleziono specyfikacji.
- Osiem języków interfejsu i aktywności, język i wygląd (jasny, ciemny, wysoki kontrast, duży tekst) wybierane na każdym urządzeniu oraz obsługa klawiatury i czytników ekranu.
- Testy: `npm test` (silnik, limity protokołu, importer quizów, widżety, tłumaczenia, pliki PWA, budowanie i dokumentacja), test przeglądarkowy w hubie z prawdziwymi połączeniami WebRTC, wrogim widżetem i wrogimi telefonami oraz `docs/compat.md` z listą kontrolną dla prawdziwych urządzeń.
- README, CHANGELOG, CONTRIBUTING i ISSUES_GOOD_FIRST napisane od nowa dla tej wersji w ośmiu językach, z dziesięcioma dobrymi pierwszymi zadaniami.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje stanu i planowanego zakresu (wywiedzione z `ISSUES_GOOD_FIRST.md`).
- Możliwość instalacji (PWA): `manifest.webmanifest`, `sw.js` i ikony wygenerowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Zmieniono
- `data/widgets/example.json` jest teraz szablonowym deskryptorem (`my-widget`, z tłumaczeniami w ośmiu językach); deskryptor minutnika odliczającego przeniesiono do `data/widgets/timer.json`, obok `poll`, `quiz`, `notes` i `whiteboard`.
- `widgets/timer/index.js` jest teraz prawdziwym minutnikiem odliczającym zamiast demonstracyjnego zaślepki.
- `schema.json`: `description` i `i18n` są wymagane (angielski jest wymagany, pozostałe siedem języków zgłasza walidator), `id` i `entry` muszą mieć stałą postać, a `permissions` przyjmuje od jednego do trzech spośród `none`, `drawing`, `storage` i `download`; `camera` i `microphone` nie są już akceptowane.
- `scripts/validate.py` sprawdza też, czy `id` równa się nazwie pliku, czy `entry` istnieje i eksportuje `mount`, czy zarezerwowane uprawnienia są odrzucane z jasnym komunikatem oraz czy tłumaczenia są kompletne (ostrzeżenie lub błąd z `--strict`).
- Workflow działa na Ubuntu 26.04 z Node.js 26 i uruchamia także testy oraz sprawdzenie budowy.

## [0.1.0] - 2026-11-13

### Dodano
- Początkowy szkielet: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
