# Çështje të mira për fillim

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · **Shqip** · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Testoni gjithë rrjedhën në një iPhone real (Safari) dhe një telefon Android real (Chrome) me listën e kontrollit te `docs/compat.md`, dhe shtoni rreshtat tuaj në tabelën e tij
- [ ] Provoni çiftimin në një rrjet shtëpie, në një Wi-Fi shkolle ose për mysafirë që izolon pajisjet dhe në një hotspot celulari; regjistroni çfarë funksionon dhe mesazhet e sakta të gabimit te `docs/compat.md`
- [ ] Merrni një skedar real kuizi Undava (ose specifikimin e tij të publikuar) dhe bëni që importuesi i kuizeve ta lexojë, me një test dhe një shënim te `docs/quiz-format.md`
- [ ] Shtoni një widget “ngre dorën”: telefonat vihen në radhë, projektori shfaq rendin dhe e lë mësuesin të thërrasë të radhësin (leje `none`)
- [ ] Shtoni një widget exit-ticket: çdo telefon zgjedh një fytyrë ose një numër nga 1 në 5 dhe mund të shtojë një koment të shkurtër; projektori shfaq totalet dhe komentet, me eksport CSV
- [ ] Shtoni një widget krijues grupesh: projektori i ndan telefonat e lidhur në grupe me madhësi të zgjedhur, me një buton rrëmbimi të ri, dhe çdo telefon sheh grupin e vet
- [ ] Kuiz: shtoni një CSV të dytë me përgjigjen e çdo telefoni për çdo pyetje, që mësuesi të shohë kush gaboi te çfarë
- [ ] Audituni faqen me një lexues ekrani (NVDA ose VoiceOver) dhe vetëm me tastierë, rregulloni çfarë nuk njoftohet ose nuk arrihet, dhe regjistroni rezultatin te `docs/compat.md`
- [ ] Rishikoni përkthimet e shkruara nga makina të ndërfaqes dhe widget-eve (fr, de, es, it, pt, hu) dhe rregulloni çfarë nuk do ta thoshte një folës amtar
- [ ] Zgjeroni testin e shfletuesit të hub-it (`tests/proiector.test.mjs`) në dhjetë ose më shumë telefona të simuluar që vizatojnë njëkohësisht, dhe raportoni sa i përgjegjshëm mbetet projektori

Krijojini të gjitha në GitHub me `scripts/create_issues.sh` (kërkon CLI `gh`).
