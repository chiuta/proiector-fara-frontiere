# Добри први задачи

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · **Македонски** · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Тестирајте го целиот тек на вистински iPhone (Safari) и вистински Android телефон (Chrome) со контролната листа во `docs/compat.md`, и додадете ги вашите редови во неговата табела
- [ ] Пробајте спарување на домашна мрежа, на училишен или гостински Wi-Fi што ги изолира уредите и на мобилна точка за пристап (hotspot); запишете што работи и точните пораки за грешки во `docs/compat.md`
- [ ] Набавете вистинска датотека за квиз од Undava (или нејзината објавена спецификација) и направете увозникот на квиз да ја чита, со тест и белешка во `docs/quiz-format.md`
- [ ] Додајте додаток „кревам рака“: телефоните се редат, проекторот го покажува редоследот и му дозволува на наставникот да го повика следниот (дозвола `none`)
- [ ] Додајте додаток „излезен лист“: секој телефон избира лице или број од 1 до 5 и може да додаде краток коментар; проекторот ги покажува збировите и коментарите, со извоз во CSV
- [ ] Додајте додаток за правење групи: проекторот ги дели поврзаните телефони на групи со избрана големина, со копче за повторно мешање, а на секој телефон му се покажува неговата група
- [ ] Квиз: додајте втор CSV со одговорот на секој телефон на секое прашање, за наставникот да види кој што погрешил
- [ ] Ревидирајте ја страницата со читач на екран (NVDA или VoiceOver) и само со тастатура, поправете што не се најавува или не е достапно и запишете го резултатот во `docs/compat.md`
- [ ] Прегледајте ги машински напишаните преводи на интерфејсот и додатоците (fr, de, es, it, pt, hu) и поправете што мајчин говорник не би рекол
- [ ] Проширете го тестот во прелистувач на hub (`tests/proiector.test.mjs`) на десет или повеќе симулирани телефони што цртаат истовремено и пријавете колку реагира проекторот

Создајте ги сите на GitHub со `scripts/create_issues.sh` (потребен е `gh` CLI).
