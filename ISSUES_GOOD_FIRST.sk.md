# Dobré prvé úlohy

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · **Slovenčina** · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Otestovať celý postup na skutočnom iPhone (Safari) a skutočnom telefóne s Androidom (Chrome) podľa kontrolného zoznamu v `docs/compat.md` a pridať svoje riadky do jeho tabuľky
- [ ] Vyskúšať párovanie v domácej sieti, na školskej alebo hosťovskej Wi-Fi, ktorá izoluje zariadenia, a na mobilnom hotspote; zaznamenať, čo funguje, a presné chybové hlásenia do `docs/compat.md`
- [ ] Získať skutočný súbor kvízu Undava (alebo jeho zverejnenú špecifikáciu) a naučiť importér kvízov čítať ho, s testom a poznámkou v `docs/quiz-format.md`
- [ ] Pridať widget „prihlásiť sa“: telefóny sa zaradia do radu, projektor ukáže poradie a umožní učiteľovi vyvolať ďalšieho (oprávnenie `none`)
- [ ] Pridať widget výstupného lístka: každý telefón vyberie tvár alebo číslo od 1 do 5 a môže pridať krátky komentár; projektor ukáže súčty a komentáre, s exportom CSV
- [ ] Pridať widget na tvorbu skupín: projektor rozdelí pripojené telefóny do skupín zvolenej veľkosti, s tlačidlom na nové zamiešanie, a každý telefón zobrazí svoju skupinu
- [ ] Kvíz: pridať druhé CSV s odpoveďou každého telefónu na každú otázku, aby učiteľ videl, kto čo urobil zle
- [ ] Auditovať stránku s čítačkou obrazovky (NVDA alebo VoiceOver) a iba s klávesnicou, opraviť, čo sa neoznamuje alebo je nedostupné, a zaznamenať výsledok do `docs/compat.md`
- [ ] Skontrolovať strojovo napísané preklady rozhrania a widgetov (fr, de, es, it, pt, hu) a opraviť, čo by rodený hovoriaci nepovedal
- [ ] Rozšíriť test hubu v prehliadači (`tests/proiector.test.mjs`) na desať alebo viac simulovaných telefónov kresliacich súčasne a nahlásiť, nakoľko pohotový projektor zostane

Vytvorte ich všetky na GitHub pomocou `scripts/create_issues.sh` (vyžaduje CLI `gh`).
