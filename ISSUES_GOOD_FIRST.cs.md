# Úlohy vhodné pro začátek

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · **Čeština** · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Otestovat celý postup na skutečném iPhonu (Safari) a skutečném telefonu s Androidem (Chrome) podle kontrolního seznamu v `docs/compat.md` a přidat své řádky do jeho tabulky
- [ ] Vyzkoušet párování v domácí síti, ve školní nebo hostující Wi-Fi, která izoluje zařízení, a na mobilním hotspotu; zaznamenat, co funguje, a přesná chybová hlášení do `docs/compat.md`
- [ ] Sehnat skutečný soubor kvízu Undava (nebo jeho publikovanou specifikaci) a naučit importér kvízů ho číst, s testem a poznámkou v `docs/quiz-format.md`
- [ ] Přidat widget „zvedněte ruku“: telefony se řadí do fronty, projektor ukazuje pořadí a umožňuje učiteli vyvolat dalšího (oprávnění `none`)
- [ ] Přidat widget výstupní lístek: každý telefon vybere obličej nebo číslo od 1 do 5 a může přidat krátký komentář; projektor ukazuje součty a komentáře, s exportem do CSV
- [ ] Přidat widget tvůrce skupin: projektor rozdělí připojené telefony do skupin zvolené velikosti, s tlačítkem pro nové zamíchání, a každý telefon ukáže svou skupinu
- [ ] Kvíz: přidat druhý CSV s odpovědí každého telefonu na každou otázku, aby učitel viděl, kdo co udělal špatně
- [ ] Provést audit stránky se čtečkou obrazovky (NVDA nebo VoiceOver) a jen s klávesnicí, opravit, co se neoznamuje nebo není dosažitelné, a zaznamenat výsledek do `docs/compat.md`
- [ ] Zkontrolovat strojově napsané překlady rozhraní a widgetů (fr, de, es, it, pt, hu) a opravit, co by rodilý mluvčí neřekl
- [ ] Rozšířit test hubu v prohlížeči (`tests/proiector.test.mjs`) na deset a více simulovaných telefonů kreslících současně a nahlásit, jak pohotový projektor zůstane

Všechny je vytvoříte na GitHubu pomocí `scripts/create_issues.sh` (vyžaduje CLI `gh`).
