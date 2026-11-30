# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 22. studenoga 2026.

🌐 https://proiector-fara-frontiere.chiuta.ro

> Pretvorite telefone u učionici u zajednički zaslon putem lokalnog WebRTC-a — bez poslužitelja, s dodacima-widgetima.

Trade-free (bez trgovine): bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljiva: stranica projektora i pet aktivnosti (mjerač vremena, anketa, kviz, ljepljive bilješke, ploča) rade u jedinstvenom `index.html`: otvorite ga na nastavnikovu uređaju, dodajte telefone pomoću QR ili tekstualnog koda, bez poslužitelja i bez računa. Aktivnosti se izvode u izoliranim okvirima. Ono što nije testirano (pravi telefoni, preglednici osim Chromiuma, pravi Wi-Fi) navedeno je u nastavku i u `docs/compat.md`.

## Što radi

- Dvije uloge na jednoj stranici: na projektoru (prikazuje zajednički zaslon i upravlja aktivnostima) i kao telefon (pridružuje se i sudjeluje). Sesija prima do 30 telefona.
- Uparivanje bez poslužitelja: svaki se telefon uparuje s projektorom razmjenom koda, kao QR okviri, fotografija koda ili zalijepljeni tekst; bez računa, bez signalnog poslužitelja, bez praćenja. Prema zadanim postavkama ništa ne napušta lokalnu mrežu.
- Pet aktivnosti: mjerač vremena s odbrojavanjem; anketa sa živim stupcima i CSV datotekom rezultata; kviz (datoteke pitanja u formatu JSON, običnog teksta ili CSV, bonus za brzinu, ljestvica rezultata, CSV datoteka bodova, do pet skupova spremljenih na uređaju) u kojem točan odgovor ostaje na projektoru dok se ne otkrije; ljepljive bilješke sa svakog telefona s tekstualnim izvozom; ploča s jednom bojom po telefonu i izvozom u PNG.
- Nastavnikove kontrole: zaključati ili otključati jedan telefon ili sve, ukloniti telefon, cijeli zaslon, držati zaslon uključenim, završiti sesiju. Telefon koji ispadne i vrati se dobiva natrag svoje ime i boju.
- Svaki uređaj ima svoj jezik (osam) i svoj izgled: svijetli ili tamni, visoki kontrast, veliki tekst.
- API za widgete i dokumentiran model dopuštenja (`docs/widget-api.md`, `docs/sandbox.md`): nova aktivnost je jedan deskriptor u `data/widgets/` plus jedna skripta u `widgets/`.
- Podrška za tipkovnicu i čitače zaslona, velike dodirne površine, raspored za uske zaslone telefona; bez praćenja, bez računa, radi izvan mreže.
- Može se instalirati kao aplikacija i dostupan je izvan mreže nakon prvog posjeta kada se poslužuje putem HTTPS-a (service worker čuva stranicu; ništa drugo se ne pohranjuje niti šalje). Otvoren iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- `node scripts/build.mjs` sastavlja jedinstveni `index.html` iz `src/` (`engine.mjs` za čistu logiku, `ui.js` za sučelje, `sandbox.js` za kôd koji se izvodi unutar okvira, `i18n.mjs`, `app.css`, `sandbox.css`) i iz `widgets/`; `--check` provjerava odgovara li stranica izvorima, uključujući hash svakog widgeta.
- Projektor je autoritet: telefon šalje zahtjeve, a projektor provjerava verziju protokola, imena, identifikatore widgeta, veličine poruka, učestalost i dopuštenja prije nego što išta upotrijebi (`docs/protocol.md`). Glasovi, odgovori i bodovi ostaju na projektoru.
- Svaka se aktivnost izvodi u `<iframe sandbox="allow-scripts" srcdoc>`: bez origina, s politikom `default-src 'none'`, jednim privatnim kanalom poruka i samo dopuštenjima koja navodi njezin deskriptor; sama stranica ne dopušta nikakve mrežne zahtjeve (`docs/sandbox.md`).
- Telefoni i projektor komuniciraju putem WebRTC podatkovnih kanala koji se uparuju ručno (QR okviri ili zalijepljeni tekst); ništa ne prolazi kroz poslužitelj, a osim ako ne unesete STUN poslužitelj, nijedan zahtjev ne napušta lokalnu mrežu.
- `npm test` provjerava jezgru, ograničenja protokola, uvoznik kviza, widgete, prijevode sučelja i widgeta, PWA datoteke i dokumentaciju; preglednički test čvorišta (`tests/proiector.test.mjs`) otvara stranicu u pravim Chromium preglednicima s pravim WebRTC vezama, neprijateljskim widgetom i neprijateljskim telefonima. Za razvoj je potreban Node.js 24 ili noviji; samoj stranici treba preglednik s ES2017 i WebRTC podatkovnim kanalima.
- `manifest.webmanifest`, `sw.js` i ikone proizvodi `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` provjerava i njih, a `npm test` provjerava podudaraju li se manifest, verzija service workera i CSP sa stranicom.

## Ograničenja

- Alfa: nijedan pravi telefon ili tablet i nijedan preglednik osim Chromiuma nisu je pokrenuli; sve je testirano u Chromiumu s pravim WebRTC vezama na jednom računalu (`docs/compat.md`).
- Prema zadanim postavkama uparivanje radi samo u istoj lokalnoj mreži. STUN poslužitelj koji unesete može ga omogućiti među mrežama (ovdje nije isprobano), ali nema releja (TURN), pa ga gostujući Wi-Fi koji izolira uređaje, VPN-ovi i mnoge školske, korporativne i mobilne mreže i dalje mogu blokirati. Svaki telefon treba vlastitu razmjenu kodova, pa dodavanje cijelog razreda traje nekoliko minuta.
- Uparivanje prikazuje IP adresu svakog uređaja drugome (dijalog prvo pita). Kanal je šifriran, ali identitet drugog uređaja nije provjeren: uparujte samo u vlastitoj prostoriji.
- Sandbox ne sprječava neprijateljsku aktivnost da zamrzne vlastiti okvir (u nekim preglednicima cijelu karticu), a aktivnost može koristiti svoj privatni kanal do njegovih granica. Dodajte samo aktivnosti čiji ste izvorni kôd pročitali (`docs/sandbox.md`).
- Kviz čita JSON datoteke, datoteke običnog teksta i CSV. Format „Undava” zatražen u prvom planu nije pronađen dokumentiran nigdje i nije testiran na pravim Undava datotekama (`docs/quiz-format.md`).
- Između sesija uređaj čuva samo vlastite postavke (ime, visoki kontrast, veliki tekst) i skupove kviza koje odlučite spremiti; rezultati, bilješke i crteži ne čuvaju se ako ih ne preuzmete. Projektor koji ponovno učita stranicu završava sesiju i telefoni se moraju ponovno upariti.
- Sesija prima do 30 telefona, što provodi jezgra; preglednički testovi koristili su najviše tri prave veze.
- Sučelje i aktivnosti postoje na osam jezika; francuska, talijanska, španjolska, portugalska, njemačka i mađarska inačica prevedene su softverom i nisu ih pregledali izvorni govornici.

## Uključite se za 5 minuta

1. Napravite fork ovog repozitorija.
2. Kopirajte `data/widgets/example.json` u `data/widgets/<id>.json` i uredite ga (shema je u `schema.json`), zatim pokrenite `python scripts/validate.py`.
3. Napišite `widgets/<id>/index.js` (vidi `docs/widget-api.md`): `export function mount(container, api)` i `strings` na svih osam jezika.
4. Testirajte čiste funkcije u `test/widgets.test.mjs`, zatim pokrenite `npm test` i `node scripts/build.mjs`.
5. Otvorite pull request s ponovno generiranim `index.html`.

## Dobri prvi zadaci

Gotove zadatke potražite u `ISSUES_GOOD_FIRST.md`.

## Licenca

Kôd: MIT. Doprineseni podaci: navedite njihov izvor; objavljuju se pod istom licencom osim ako datoteka ne kaže drukčije.

## Podrška

Ako vam je ovaj projekt koristan, možete [mi kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se tako da u svoj pull request napišete `@all-contributors please add @you for data`.
