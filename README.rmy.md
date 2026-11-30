# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Palutni neve: 22 novembre 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Kerel e telefonuria andi klasa jekh ekran maškar le averende, pe lokalo WebRTC — bi serveroskoro, le plugin-widgetsa.

Trade-free (bi bikinipaskoro): bi dikhimasko, bi reklami, bi conturja, kerela buti offline.

## Pozicia

Alfa, ekhanutni te xasnaluvel: e proiectoreskiri pagina thaj pandž aktivitetura (timer, sondaj, quiz, lipimange bilete, tabla) kerena buti andi jekh `index.html`: putren la pe e ucitelesko aparato, čhuven e telefonuria le QR-ha vaj le lekhimaske kodosa, bi serveroskoro thaj bi conto. E aktivitetura phiren andi izolime frame-uria. So na sas probime (čačutne telefonuria, browserura averestar sar Chromium, čačutno Wi-Fi) si pherdo tele thaj andi `docs/compat.md`.

## So kerel

- Duj rolje andi jekh pagina: ko proiector (sikavel e maškarutni ekran thaj rodel le aktivitetura) thaj sar telefon (jekhetanipe thaj lel than). Jekh sesia ažukerel ži ko 30 telefonuria.
- Phandipe bi serveroskoro: sakova telefon phandela pe le proiectoreja ando than e kodoskoro, sar QR-frame-uria, fotografia e kodoskiri vaj lekhimasko ande čhiplo; bi conto, bi signalizimasko server, bi dikhimasko. Sar si pe-lašo, ništa našelas andar e lokalo rjeta.
- Pandž aktivitetura: jekh timer so ginavel palal; jekh sondaj le džidžile stĺpcurtenca thaj jekh CSV e rezultatosko; jekh quiz (e puchimaske files sar JSON, lek simplo lekhimasko vaj CSV, bonus vaš e zurali, ekrano le punktenca, CSV le punktenca, ži ko pandž kompleturia garude ando aparato) kaj e čači vakeriba ačhel pe proiector dži kaj avela sikavdi; lipimange bilete katar sakova telefon le lekhimaske eksportosa; jekh tabla jekh kolori vaš sakova telefon thaj eksportos andi PNG.
- Le ucitelesko kontrola: phandel vaj putrel jekh telefon vaj sa, hasarel jekh telefon, pherdo ekran, ačhaarel o ekran te na mulel, agorisarel e sesia. Jekh telefon so našavel thaj boldel pal le polo piravel pale piro nav thaj kolori.
- Sakova aparato si les peskiri čhib (oxto) thaj peskiro dikhipe: ladžavo vaj kalo, zuralo kontrast, baro lekhipe.
- Jekh API vaš widget-urja thaj jekh dokumentimo model le permisiongo (`docs/widget-api.md`, `docs/sandbox.md`): jekh nevi aktivitet si jekh descriptor andi `data/widgets/` thaj jekh script andi `widgets/`.
- Zor vaš tastatura thaj vaš le ekranoskere ginavne, bare thaj lašo džaneskere pučhipa, jekh layout vaš le uzo telefonengere ekrana; bi dikhimasko, bi conturja, kerela buti offline.
- Šaj te instalinel sar aplikacia thaj si offline palal e jekhto avipe kana si dino pe HTTPS (jekh service worker garuvel e pagina; ništa aver na garuvel thaj na bičhalel). Putardi andar jekh telo-lino file, kerela buti sar o isto, bi instalimasko.

## Sar kerela buti

- `node scripts/build.mjs` khedel e jekh `index.html` andar `src/` (`engine.mjs` vaš e čači logika, `ui.js` vaš e interface, `sandbox.js` vaš o kod so phirel andre andi frame, `i18n.mjs`, `app.css`, `sandbox.css`) thaj andar `widgets/`; `--check` dikhel te e pagina si sar le čačutne, uzo hash sakova widget-oskoro.
- O proiector si o autoritet: jekh telefon bičhalel rodimata, thaj o proiector dikhel e versia le protokolosko, le nava, le widget id-urja, o baripe le mesajengo, e frekvenca thaj le permisionurja angla te xasnalarel vareso (`docs/protocol.md`). Le glasurja, le vakeribe thaj le punktenca ačhen pe proiector.
- Sakova aktivitet phirel andi `<iframe sandbox="allow-scripts" srcdoc>`: bi origin, jekh politika `default-src 'none'`, jekh privato kanal vaš mesaja thaj numai le permisiongo so si ramome andi peski descriptor; e pagina korkori na dela nijekh rjetakiro rodipe (`docs/sandbox.md`).
- Le telefonuria thaj o proiector vakeren pe WebRTC data-kanalenca so si phandle vasteha (QR-frame-uria vaj lekhimasko čhipime); ništa na džal prekal jekh server, thaj te na čhuves jekh STUN server, nijekh rodipe na džal avri andar e lokalo rjeta.
- `npm test` dikhel e engine, le limitura le protokolosko, e importer le quizosko, le widget-urja, le them le interfaceskere thaj le widget-urengere, le PWA files thaj e dokumentacia; o browserosko test le hubosko (`tests/proiector.test.mjs`) putrel e pagina andi čačutne Chromium browserura le čačutne WebRTC phandipenca, jekh dušmanesko widget thaj dušmane telefonuria. Vaš e butjarimaski trubul Node.js 24 vaj nevo; e pagina korkori trubul jekh browser le ES2017 thaj le WebRTC data-kanalenca.
- `manifest.webmanifest`, `sw.js` thaj le ikonurja si kerde katar `node scripts/build.mjs` prekal o ekhetanipaskero kit (`pwa` andi `src/app.json`); `--check` dikhel the len, thaj `npm test` dikhel te o manifest, e versia le service worker-oskiri thaj o CSP si sar e pagina.

## Limiturja

- Alfa: nijekh čačutno telefon vaj tablet, thaj nijekh browser averestar sar Chromium, na phirdine la; sa sas probime andi Chromium le čačutne WebRTC phandipenca pe jekh mašina (`docs/compat.md`).
- Sar si pe-lašo, o phandipe kerela buti numai pe e ista lokalo rjeta. Jekh STUN server so čhuves šaj te del les maškar rjetenca (na si probime kaj), numa nane relay (TURN), tai guesturengo Wi-Fi so izolinel le aparatura, le VPN-urja thaj but školjakere, firmengere thaj mobilne rjeta šaj te phandel les. Sakova telefon trubul peskiro ekhetano kodengo, aso te čhuves sa jekh klasa lel nekobor minutura.
- O phandipe sikavel sakova aparatosko IP adresa le averese (o dialogo puchel angla). O kanal si šifrimo, numa o identiteto le aver aparatosko na si dikhlo: phandel tut numai andi tiri koaha.
- E sandbox na ačhavel jekh dušmanesko aktivitet te phandel peski frame (andi nekobor browserura sa e tab), thaj jekh aktivitet šaj te xasnalarel peskiro privato kanal ži ko peskere limiturja. Čhu numai aktivitetura save sorsa tu ginavdan (`docs/sandbox.md`).
- O quiz ginavel JSON, simplo lekhimasko thaj CSV files. O format „Undava” so rodlas ando jekhto plan na sas arakhlo dokumentimo khanči thaj na sas probimo pe čačutne Undava files (`docs/quiz-format.md`).
- Maškar le sesie jekh aparato garuvel numai peskere setingurja (nav, zuralo kontrast, baro lekhipe) thaj le quiz-komplturia so alosares te garuves; le rezultaturja, le lipimange bilete thaj le ladžaripe na garuvena te na telo-las len. Jekh proiector so boldel e pagina agorisarel e sesia thaj le telefonuria si te phandel pe pale.
- Jekh sesia ažukerel ži ko 30 telefonuria, so e engine kerel te ačhel; le browserosko testurja xasnalardine ko buteder trin čačutne phandipena.
- O interface thaj le aktivitetura si andi oxto čhiba; kala andi francuzitiko, italiano, španjolsko, portugalsko, nemcko thaj ungriko sas pharurde katar software thaj nane dikhle katar manuša so vakeren les ande peski čhib.

## Del tut ande 5 minutura

1. Kere jekh fork e kale repozitoriosko.
2. Kopiril `data/widgets/example.json` andi `data/widgets/<id>.json` thaj ladžar les (schema andi `schema.json`), pal kera `python scripts/validate.py`.
3. Ramo `widgets/<id>/index.js` (dikh `docs/widget-api.md`): `export function mount(container, api)` thaj `strings` andi sa le oxto čhiba.
4. Proba le čačutne funkcie andi `test/widgets.test.mjs`, pal kera `npm test` thaj `node scripts/build.mjs`.
5. Putar jekh pull request le nevo kerdo `index.html`.

## Lašo džaneskere jekhte butja

Dikh `ISSUES_GOOD_FIRST.md` vaš gata butja.

## Licenca

Kod: MIT. Del kerde data: phen lengiri sorsa; si pherdi tele e ista licenca te na phenel o file aver.

## Zor

Te si kado projekt xasnalo, šaj [te kinel man jekh kafa](https://buymeacoffee.com/echo.of.the.strings).

## Del-ando

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Čhu tut korkori kana ramosares `@all-contributors please add @you for data` andi tiri pull request.
