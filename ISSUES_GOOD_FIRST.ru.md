# Задачи для начинающих

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · **Русский** · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Проверить весь процесс на настоящем iPhone (Safari) и настоящем телефоне Android (Chrome) по контрольному списку из `docs/compat.md` и добавить свои строки в его таблицу
- [ ] Попробовать сопряжение в домашней сети, в школьной или гостевой сети Wi-Fi, изолирующей устройства, и на мобильной точке доступа; записать в `docs/compat.md`, что работает, и точные сообщения об ошибках
- [ ] Раздобыть настоящий файл викторины Undava (или её опубликованную спецификацию) и научить импортёр викторин его читать, с тестом и примечанием в `docs/quiz-format.md`
- [ ] Добавить виджет «поднять руку»: телефоны выстраиваются в очередь, проектор показывает порядок и позволяет учителю вызвать следующего (разрешение `none`)
- [ ] Добавить виджет «билет на выходе»: каждый телефон выбирает смайлик или число от 1 до 5 и может добавить короткий комментарий; проектор показывает итоги и комментарии, с экспортом в CSV
- [ ] Добавить виджет для составления групп: проектор делит подключённые телефоны на группы выбранного размера, с кнопкой перемешивания, а каждому телефону показывается его группа
- [ ] Викторина: добавить второй CSV с ответом каждого телефона на каждый вопрос, чтобы учитель видел, кто в чём ошибся
- [ ] Проверить страницу с программой экранного доступа (NVDA или VoiceOver) и только с клавиатуры, исправить то, что не озвучивается или недоступно, и записать результат в `docs/compat.md`
- [ ] Проверить машинные переводы интерфейса и виджетов (fr, de, es, it, pt, hu) и исправить то, что носитель языка не сказал бы
- [ ] Расширить браузерный тест хаба (`tests/proiector.test.mjs`) до десяти и более имитируемых телефонов, рисующих одновременно, и сообщить, насколько отзывчивым остаётся проектор

Создайте их все на GitHub с помощью `scripts/create_issues.sh` (нужен `gh` CLI).
