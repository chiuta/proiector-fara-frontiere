# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://proiector-fara-frontiere.chiuta.ro

> Igu la telefonojn de la klasĉambro komuna ekrano per loka WebRTC – sen servilo, kun kromprogramaj fenestraĵoj.

Trade-free (sen komercado): sen spurado, sen reklamoj, sen kontoj, funkcias senrete.

## Stato

Alfa, uzebla: la projekcia paĝo kaj kvin aktivecoj (tempigilo, enketo, kvizo, glumemoriloj, tabulo) funkcias en la unusola `index.html`: malfermu ĝin en la aparato de la instruisto, aldonu telefonojn per QR-kodo aŭ teksta kodo, sen servilo kaj sen konto. La aktivecoj funkcias en izolitaj kadroj. Kio ne estis provita (veraj telefonoj, retumiloj krom Chromium, vera Wi-Fi) estas listigita sube kaj en `docs/compat.md`.

## Kion ĝi faras

- Du roloj en unu paĝo: ĉe la projekciilo (ĝi montras la komunan ekranon kaj regas la aktivecojn) kaj kiel telefono (ĝi aliĝas kaj partoprenas). Unu seanco povas enhavi ĝis 30 telefonojn.
- Parigo sen servilo: ĉiu telefono estas parigita kun la projekciilo per interŝanĝo de kodo, kiel QR-kadroj, foto de la kodo aŭ algluita teksto; sen konto, sen signala servilo, sen spurado. Defaŭlte nenio forlasas la lokan reton.
- Kvin aktivecoj: malantaŭen kalkulanta tempigilo; enketo kun vivaj stangoj kaj CSV de la rezulto; kvizo (demandodosieroj kiel JSON, simpla teksto aŭ CSV, rapideca bonuso, poentartabelo, CSV de la poentoj, ĝis kvin aroj konservitaj en la aparato) en kiu la ĝusta respondo restas ĉe la projekciilo ĝis ĝi estas rivelita; glumemoriloj el ĉiu telefono kun teksta eksporto; tabulo kun unu koloro por telefono kaj PNG-eksporto.
- Instruistaj reguliloj: ŝlosi aŭ malŝlosi unu telefonon aŭ ĉiujn, forigi telefonon, plenekrano, teni la ekranon ŝaltita, fini la seancon. Telefono, kiu defalas kaj revenas, rericevas sian nomon kaj koloron.
- Ĉiu aparato havas sian propran lingvon (ok) kaj sian propran aspekton: hela aŭ malhela, alta kontrasto, grandaj literoj.
- API por fenestraĵoj kaj dokumentita permesmodelo (`docs/widget-api.md`, `docs/sandbox.md`): nova aktiveco estas unu priskribilo en `data/widgets/` kaj unu skripto en `widgets/`.
- Subteno de klavaro kaj ekranlegilo, grandaj tuŝceloj, aranĝo por mallarĝaj telefonekranoj; sen spurado, sen kontoj, funkcias senrete.
- Instalebla kiel aplikaĵo kaj disponebla senrete post la unua vizito, kiam servata per HTTPS (service worker konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermita el elŝutita dosiero ĝi funkcias same, sen instalo.

## Kiel ĝi funkcias

- `node scripts/build.mjs` kunmetas la unusolan `index.html` el `src/` (`engine.mjs` por la pura logiko, `ui.js` por la interfaco, `sandbox.js` por la kodo, kiu funkcias en kadro, `i18n.mjs`, `app.css`, `sandbox.css`) kaj el `widgets/`; `--check` kontrolas, ke la paĝo kongruas kun la fontoj, inkluzive de la haŝo de ĉiu fenestraĵo.
- La projekciilo estas la aŭtoritato: telefono sendas petojn, kaj la projekciilo kontrolas la protokolversion, nomojn, identigilojn de fenestraĵoj, grandojn de mesaĝoj, frekvencojn kaj permesojn antaŭ ol uzi ion ajn (`docs/protocol.md`). Voĉoj, respondoj kaj poentoj restas ĉe la projekciilo.
- Ĉiu aktiveco funkcias en `<iframe sandbox="allow-scripts" srcdoc>`: sen deveno (origin), kun politiko `default-src 'none'`, unu privata mesaĝkanalo kaj nur la permesoj listigitaj en ĝia priskribilo; la paĝo mem permesas neniun retan peton (`docs/sandbox.md`).
- Telefonoj kaj projekciilo komunikas per datumkanaloj de WebRTC, kiuj estas parigitaj mane (QR-kadroj aŭ algluita teksto); nenio trapasas servilon, kaj krom se vi enigas STUN-servilon, neniu peto forlasas la lokan reton.
- `npm test` kontrolas la motoron, la protokolajn limojn, la kvizimportilon, la fenestraĵojn, la tradukojn de la interfaco kaj de la fenestraĵoj, la PWA-dosierojn kaj la dokumentaron; la retumila testo de la nabo (`tests/proiector.test.mjs`) malfermas la paĝon en veraj Chromium-retumiloj kun veraj WebRTC-konektoj, malamika fenestraĵo kaj malamikaj telefonoj. Evoluigo postulas Node.js 24 aŭ pli novan; la paĝo mem postulas retumilon kun ES2017 kaj datumkanaloj de WebRTC.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktitaj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` kontrolas ankaŭ ilin, kaj `npm test` kontrolas, ke la manifesto, la versio de service worker kaj la CSP kongruas kun la paĝo.

## Limoj

- Alfa: neniu vera telefono aŭ tabulkomputilo, kaj neniu retumilo krom Chromium, ĝin funkciigis; ĉio estis provita en Chromium kun veraj WebRTC-konektoj sur unu maŝino (`docs/compat.md`).
- Defaŭlte parigo funkcias nur en la sama loka reto. STUN-servilo, kiun vi enigas, eble ebligas ĝin inter retoj (ne provita ĉi tie), sed ne ekzistas relajso (TURN), do gastaj Wi-Fi-retoj, kiuj izolas aparatojn, VPN-oj kaj multaj lernejaj, entreprenaj kaj ĉelaj retoj ankoraŭ povas bloki ĝin. Ĉiu telefono bezonas sian propran interŝanĝon de kodoj, do aldoni tutan klason daŭras kelkajn minutojn.
- Parigo montras la IP-adreson de ĉiu aparato al la alia (la dialogo demandas antaŭe). La kanalo estas ĉifrita, sed la identeco de la alia aparato ne estas kontrolata: parigu nur en via propra ĉambro.
- La sablokesto (sandbox) ne haltigas malamikan aktivecon por frostigi sian propran kadron (en kelkaj retumiloj la tutan langeton), kaj aktiveco povas uzi sian privatan kanalon ĝis ĝiaj limoj. Aldonu nur aktivecojn, kies fontkodon vi legis (`docs/sandbox.md`).
- La kvizo legas JSON-, simplatekstajn kaj CSV-dosierojn. La formato „Undava“ petita en la unua plano ne troviĝis dokumentita ie ajn kaj ne estis provita kun veraj Undava-dosieroj (`docs/quiz-format.md`).
- Inter seancoj aparato konservas nur siajn proprajn agordojn (nomo, alta kontrasto, grandaj literoj) kaj la kvizarojn, kiujn vi elektas konservi; rezultoj, notoj kaj desegnaĵoj ne estas konservataj, krom se vi elŝutas ilin. Projekciilo, kiu reŝargas la paĝon, finas la seancon kaj la telefonoj devas pariĝi denove.
- Unu seanco povas enhavi ĝis 30 telefonojn, kion la motoro altrudas; la retumilaj testoj uzis maksimume tri verajn konektojn.
- La interfaco kaj la aktivecoj ekzistas en ok lingvoj; tiuj en la franca, itala, hispana, portugala, germana kaj hungara estis tradukitaj per programaro kaj ne estis kontrolitaj de denaskaj parolantoj.

## Kontribuu en 5 minutoj

1. Forku ĉi tiun deponejon.
2. Kopiu `data/widgets/example.json` al `data/widgets/<id>.json` kaj redaktu ĝin (skemo en `schema.json`), poste rulu `python scripts/validate.py`.
3. Skribu `widgets/<id>/index.js` (vidu `docs/widget-api.md`): `export function mount(container, api)` kaj `strings` en ĉiuj ok lingvoj.
4. Testu la purajn funkciojn en `test/widgets.test.mjs`, poste rulu `npm test` kaj `node scripts/build.mjs`.
5. Malfermu tirpeton (pull request) kun la regenerita `index.html`.

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Licenco

Kodo: MIT. Kontribuitaj datumoj: indiku ilian fonton; ili estas eldonitaj sub la sama licenco, krom se la dosiero diras alie.

## Subteno

Se ĉi tiu projekto utilas, vi povas [aĉeti kafon por mi](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via tirpeto.
