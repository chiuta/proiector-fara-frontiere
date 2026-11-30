# Dobre pierwsze zadania

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · **Polski** · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Przetestować cały przepływ na prawdziwym iPhonie (Safari) i prawdziwym telefonie z Androidem (Chrome) za pomocą listy kontrolnej z `docs/compat.md` i dodać swoje wiersze do jej tabeli
- [ ] Wypróbować parowanie w sieci domowej, w szkolnej lub gościnnej sieci Wi-Fi izolującej urządzenia oraz w hotspocie komórkowym; zapisać w `docs/compat.md`, co działa, i dokładne komunikaty o błędach
- [ ] Zdobyć prawdziwy plik quizu Undava (lub jego opublikowaną specyfikację) i sprawić, by importer quizów go czytał, z testem i notatką w `docs/quiz-format.md`
- [ ] Dodać widżet „podnieś rękę": telefony ustawiają się w kolejce, projektor pokazuje kolejność i pozwala nauczycielowi wywołać następny telefon (uprawnienie `none`)
- [ ] Dodać widżet biletu wyjścia: każdy telefon wybiera buźkę lub liczbę od 1 do 5 i może dodać krótki komentarz; projektor pokazuje sumy i komentarze, z eksportem CSV
- [ ] Dodać widżet tworzenia grup: projektor dzieli połączone telefony na grupy wybranej wielkości, z przyciskiem ponownego tasowania, a każdy telefon pokazuje swoją grupę
- [ ] Quiz: dodać drugi plik CSV z odpowiedzią każdego telefonu na każde pytanie, aby nauczyciel widział, kto w czym się pomylił
- [ ] Zbadać stronę za pomocą czytnika ekranu (NVDA lub VoiceOver) i samej klawiatury, poprawić to, co nie jest zapowiadane lub osiągalne, i zapisać wynik w `docs/compat.md`
- [ ] Przejrzeć napisane maszynowo tłumaczenia interfejsu i widżetów (fr, de, es, it, pt, hu) i poprawić to, czego rodzimy użytkownik języka by nie powiedział
- [ ] Rozszerzyć test przeglądarkowy huba (`tests/proiector.test.mjs`) do dziesięciu lub więcej symulowanych telefonów rysujących jednocześnie i zgłosić, jak responsywny pozostaje projektor

Utwórz je wszystkie na GitHubie za pomocą `scripts/create_issues.sh` (wymaga CLI `gh`).
