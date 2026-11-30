# Перші прості задачі

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · **Українська** · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Перевірити весь потік на справжньому iPhone (Safari) і справжньому телефоні Android (Chrome) за переліком у `docs/compat.md` та додати свої рядки до його таблиці
- [ ] Спробувати з'єднання в домашній мережі, у шкільному чи гостьовому Wi-Fi, що ізолює пристрої, і на мобільній точці доступу; записати, що працює, і точні повідомлення про помилки в `docs/compat.md`
- [ ] Отримати справжній файл вікторини Undava (або її опубліковану специфікацію) і зробити так, щоб імпортер вікторин його читав, з тестом і приміткою в `docs/quiz-format.md`
- [ ] Додати віджет «підніміть руку»: телефони стають у чергу, проєктор показує порядок і дозволяє вчителеві викликати наступного (дозвіл `none`)
- [ ] Додати віджет «квиток на вихід»: кожен телефон обирає обличчя чи число від 1 до 5 і може додати короткий коментар; проєктор показує підсумки та коментарі, з експортом у CSV
- [ ] Додати віджет розподілу на групи: проєктор ділить підключені телефони на групи обраного розміру, з кнопкою перемішування, а кожен телефон показує свою групу
- [ ] Вікторина: додати другий CSV з відповіддю кожного телефону на кожне запитання, щоб учитель бачив, хто в чому помилився
- [ ] Перевірити сторінку з екранним читачем (NVDA або VoiceOver) і лише з клавіатури, виправити те, що не оголошується або недосяжне, і записати результат у `docs/compat.md`
- [ ] Переглянути машинні переклади інтерфейсу та віджетів (fr, de, es, it, pt, hu) і виправити те, чого не сказав би носій мови
- [ ] Розширити браузерний тест hub (`tests/proiector.test.mjs`) до десяти чи більше змодельованих телефонів, що малюють одночасно, і повідомити, наскільки чутливим залишається проєктор

Створіть їх усі на GitHub за допомогою `scripts/create_issues.sh` (потрібен CLI `gh`).
