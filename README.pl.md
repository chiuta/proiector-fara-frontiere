# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Zamień telefony w klasie we wspólny ekran przez lokalne WebRTC – bez serwera, z widżetami jako wtyczkami.

Bez handlu (trade-free): bez śledzenia, bez reklam, bez kont, działa offline.

## Status

Alfa, nadaje się do użytku: strona projektora i pięć aktywności (stoper, ankieta, quiz, karteczki samoprzylepne, tablica) działają w jednym pliku `index.html`: otwórz go na urządzeniu nauczyciela, dodaj telefony za pomocą kodu QR lub kodu tekstowego, bez serwera i bez konta. Aktywności działają w izolowanych ramkach. To, co nie zostało przetestowane (prawdziwe telefony, przeglądarki inne niż Chromium, prawdziwe Wi-Fi), wymieniono poniżej i w `docs/compat.md`.

## Co robi

- Dwie role w jednej stronie: przy projektorze (pokazuje wspólny ekran i steruje aktywnościami) oraz jako telefon (dołącza i bierze udział). Sesja obejmuje do 30 telefonów.
- Parowanie bez serwera: każdy telefon jest parowany z projektorem przez wymianę kodu, w postaci klatek QR, zdjęcia kodu lub wklejonego tekstu; bez konta, bez serwera sygnalizacyjnego, bez śledzenia. Domyślnie nic nie opuszcza sieci lokalnej.
- Pięć aktywności: stoper odliczający; ankieta z paskami na żywo i plikiem CSV z wynikiem; quiz (pliki z pytaniami w formacie JSON, jako zwykły tekst lub CSV, premia za szybkość, tablica wyników, plik CSV z wynikami, do pięciu zestawów zapisanych na urządzeniu), w którym poprawna odpowiedź pozostaje na projektorze, dopóki nie zostanie ujawniona; karteczki samoprzylepne z każdego telefonu z eksportem tekstowym; tablica z jednym kolorem na telefon i eksportem do PNG.
- Sterowanie nauczyciela: blokowanie lub odblokowywanie jednego telefonu albo wszystkich, usuwanie telefonu, pełny ekran, utrzymywanie ekranu włączonego, zakończenie sesji. Telefon, który się rozłączy i wróci, odzyskuje swoją nazwę i kolor.
- Każde urządzenie ma własny język (osiem) i własny wygląd: jasny lub ciemny, wysoki kontrast, duży tekst.
- API widżetów i udokumentowany model uprawnień (`docs/widget-api.md`, `docs/sandbox.md`): nowa aktywność to jeden deskryptor w `data/widgets/` i jeden skrypt w `widgets/`.
- Obsługa klawiatury i czytników ekranu, duże obszary dotykowe, układ dla wąskich ekranów telefonów; bez śledzenia, bez kont, działa offline.
- Można ją zainstalować jako aplikację i po pierwszej wizycie jest dostępna offline, gdy jest serwowana przez HTTPS (service worker przechowuje stronę; nic więcej nie jest zapisywane ani wysyłane). Otwarta z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- `node scripts/build.mjs` składa pojedynczy `index.html` ze `src/` (`engine.mjs` dla czystej logiki, `ui.js` dla interfejsu, `sandbox.js` dla kodu działającego wewnątrz ramki, `i18n.mjs`, `app.css`, `sandbox.css`) oraz z `widgets/`; `--check` weryfikuje, że strona odpowiada źródłom, wraz z hashem każdego widżetu.
- Projektor jest autorytetem: telefon wysyła żądania, a projektor sprawdza wersję protokołu, nazwy, identyfikatory widżetów, rozmiary wiadomości, częstotliwości i uprawnienia, zanim cokolwiek wykorzysta (`docs/protocol.md`). Głosy, odpowiedzi i wyniki pozostają na projektorze.
- Każda aktywność działa w `<iframe sandbox="allow-scripts" srcdoc>`: bez źródła (origin), z polityką `default-src 'none'`, jednym prywatnym kanałem komunikatów i tylko tymi uprawnieniami, które wymienia jej deskryptor; sama strona nie zezwala na żadne żądanie sieciowe (`docs/sandbox.md`).
- Telefony i projektor komunikują się przez kanały danych WebRTC parowane ręcznie (klatki QR lub wklejony tekst); nic nie przechodzi przez serwer, a jeśli nie podasz serwera STUN, żadne żądanie nie opuszcza sieci lokalnej.
- `npm test` sprawdza silnik, limity protokołu, importer quizów, widżety, tłumaczenia interfejsu i widżetów, pliki PWA oraz dokumentację; test przeglądarkowy huba (`tests/proiector.test.mjs`) otwiera stronę w prawdziwych przeglądarkach Chromium z prawdziwymi połączeniami WebRTC, wrogim widżetem i wrogimi telefonami. Programowanie wymaga Node.js 24 lub nowszego; sama strona wymaga przeglądarki z ES2017 i kanałami danych WebRTC.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` weryfikuje je również, a `npm test` sprawdza, czy manifest, wersja service workera i CSP zgadzają się ze stroną.

## Ograniczenia

- Alfa: żaden prawdziwy telefon ani tablet i żadna przeglądarka inna niż Chromium jej nie uruchomiły; wszystko przetestowano w Chromium z prawdziwymi połączeniami WebRTC na jednej maszynie (`docs/compat.md`).
- Domyślnie parowanie działa tylko w tej samej sieci lokalnej. Podany przez Ciebie serwer STUN może umożliwić je między sieciami (nie wypróbowano tego tutaj), ale nie ma przekaźnika (TURN), więc nadal mogą je blokować gościnne sieci Wi-Fi izolujące urządzenia, sieci VPN oraz wiele sieci szkolnych, firmowych i komórkowych. Każdy telefon wymaga własnej wymiany kodów, więc dodanie całej klasy zajmuje kilka minut.
- Parowanie pokazuje adres IP każdego urządzenia drugiemu (okno dialogowe najpierw pyta o zgodę). Kanał jest szyfrowany, ale tożsamość drugiego urządzenia nie jest weryfikowana: paruj tylko we własnym pomieszczeniu.
- Piaskownica nie powstrzymuje wrogiej aktywności przed zawieszeniem własnej ramki (w niektórych przeglądarkach całej karty), a aktywność może korzystać ze swojego prywatnego kanału aż do jego limitów. Dodawaj tylko aktywności, których kod źródłowy przeczytałeś (`docs/sandbox.md`).
- Quiz czyta pliki JSON, zwykły tekst i CSV. Format „Undava”, o który prosił pierwszy plan, nie został nigdzie znaleziony w dokumentacji i nie był testowany na prawdziwych plikach Undava (`docs/quiz-format.md`).
- Między sesjami urządzenie zachowuje tylko własne ustawienia (nazwa, wysoki kontrast, duży tekst) oraz zestawy quizów, które wybierzesz do zapisania; wyniki, karteczki i rysunki nie są zachowywane, dopóki ich nie pobierzesz. Projektor, który przeładuje stronę, kończy sesję i telefony muszą się sparować ponownie.
- Sesja obejmuje do 30 telefonów, co egzekwuje silnik; testy przeglądarkowe wykorzystywały co najwyżej trzy prawdziwe połączenia.
- Interfejs i aktywności istnieją w ośmiu językach; wersje francuska, włoska, hiszpańska, portugalska, niemiecka i węgierska zostały przetłumaczone programowo i nie były sprawdzane przez rodzimych użytkowników języka.

## Dołącz do współtworzenia w 5 minut

1. Zrób fork tego repozytorium.
2. Skopiuj `data/widgets/example.json` do `data/widgets/<id>.json` i edytuj go (schemat w `schema.json`), a następnie uruchom `python scripts/validate.py`.
3. Napisz `widgets/<id>/index.js` (zob. `docs/widget-api.md`): `export function mount(container, api)` oraz `strings` we wszystkich ośmiu językach.
4. Przetestuj czyste funkcje w `test/widgets.test.mjs`, a potem uruchom `npm test` i `node scripts/build.mjs`.
5. Otwórz pull request z ponownie wygenerowanym `index.html`.

## Dobre pierwsze zadania

Gotowe zadania znajdziesz w `ISSUES_GOOD_FIRST.md`.

## Licencja

Kod: MIT. Dane wniesione: podaj ich źródło; są udostępniane na tej samej licencji, chyba że plik stanowi inaczej.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodaj siebie poleceniem `@all-contributors please add @you for data` w swoim pull requeście.
