# Współtworzenie — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Skopiuj `data/widgets/example.json` do `data/widgets/<id>.json` i edytuj go (schemat w `schema.json`), a następnie uruchom `python scripts/validate.py`.
3. Napisz `widgets/<id>/index.js` (zob. `docs/widget-api.md`): `export function mount(container, api)` oraz `strings` we wszystkich ośmiu językach.
4. Przetestuj funkcje czyste w `test/widgets.test.mjs`, a następnie uruchom `npm test` i `node scripts/build.mjs`.
5. Otwórz pull request z ponownie wygenerowanym `index.html`.

## Zasady

- Jedna aktywność = jeden deskryptor (`data/widgets/<id>.json`) + jeden widżet (`widgets/<id>/index.js`) + testy.
- Zawsze podawaj źródło.
- Wnoś tylko materiał, którym wolno Ci legalnie się dzielić (żadnego kopiowanego tekstu chronionego prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie aktywności

1. Dodaj `data/widgets/<id>.json` (zacznij od `data/widgets/example.json`; schemat w `schema.json`) i uruchom `python scripts/validate.py`. `id`, nazwa pliku, katalog pod `widgets/` i `entry` muszą się zgadzać. Wymień jak najmniej `permissions`, które wystarczą: `none`, `drawing`, `storage` lub `download`; `camera` i `microphone` są zarezerwowane i odrzucane (zob. `docs/sandbox.md`).
2. Napisz `widgets/<id>/index.js` jako moduł ES (składnia ES2017, bez importów) z `export function mount(container, api)` i `export const strings` we wszystkich ośmiu językach (zob. `docs/widget-api.md`). Bez sieci, bez pamięci przeglądarki, bez `parent`, bez `eval`, bez HTML budowanego z tekstu: `npm test` ich odrzuca, a builder odrzuca `<!--`, `<script` i `</script` w źródle.
3. Traktuj każdy komunikat z telefonu jako niezaufany: sprawdzaj typy, zakresy i długości na projektorze, trzymaj tam poprawne odpowiedzi i wyniki, a telefonom wysyłaj tylko to, czego potrzebują. Zmiana kształtu komunikatu lub limitu w `src/engine.mjs` oznacza podniesienie `PROTO` i aktualizację `docs/protocol.md` (test porównuje jego tabelę z kodem).
4. Ostyluj widżet w `widgets/<id>/style.css` z własnym prefiksem klas i zmiennymi motywu. Zachowaj cele dotykowe co najmniej 44 piksele, widoczny fokus, etykietę przy każdej kontrolce i komunikaty na żywo (`api.announce`) o tym, co zmienia się na ekranie; sprawdź wysoki kontrast i duży tekst.
5. Napisz testy w `test/widgets.test.mjs` dla eksportowanych funkcji czystych, wyłącznie z wymyślonymi danymi, i uruchom `npm test`.
6. Uruchom `node scripts/build.mjs` i zatwierdź ponownie wygenerowane `index.html`, `sw.js` i `app.json` razem z `src/` i `widgets/`.
