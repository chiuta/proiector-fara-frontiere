# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 22 nëntor 2026

🌐 https://proiector-fara-frontiere.chiuta.ro

> Ktheni telefonat e klasës në një ekran të përbashkët përmes WebRTC lokal – pa server, me miniaplikacione shtesë.

Trade-free (pa tregtizim): pa gjurmim, pa reklama, pa llogari, funksionon pa internet.

## Gjendja

Alfa, e përdorshme: faqja e projektorit dhe pesë veprimtaritë (kohëmatësi, sondazh, kuiz, shënime ngjitëse, tabelë) funksionojnë në skedarin e vetëm `index.html`: hapeni në pajisjen e mësuesit, shtoni telefonat me një kod QR ose tekst, pa server dhe pa llogari. Veprimtaritë ekzekutohen në korniza të izoluara. Ajo që nuk është provuar (telefona të vërtetë, shfletues të ndryshëm nga Chromium, Wi-Fi i vërtetë) renditet më poshtë dhe te `docs/compat.md`.

## Çfarë bën

- Dy role në një faqe: te projektori (shfaq ekranin e përbashkët dhe kontrollon veprimtaritë) dhe si telefon (bashkohet dhe merr pjesë). Një seancë mban deri në 30 telefona.
- Çiftim pa server: çdo telefon çiftohet me projektorin duke shkëmbyer një kod, si korniza QR, si fotografi të kodit ose si tekst të ngjitur; pa llogari, pa server sinjalizimi, pa gjurmim. Si parazgjedhje asgjë nuk del nga rrjeti lokal.
- Pesë veprimtari: një kohëmatës numërimi mbrapsht; një sondazh me shtylla të drejtpërdrejta dhe një CSV të rezultatit; një kuiz (skedarë pyetjesh si JSON, tekst i thjeshtë ose CSV, bonus shpejtësie, tabelë rezultatesh, një CSV me pikët, deri në pesë grupe të ruajtura në pajisje) në të cilin përgjigjja e saktë mbetet te projektori derisa të zbulohet; shënime ngjitëse nga çdo telefon me eksport teksti; një tabelë me një ngjyrë për çdo telefon dhe eksport PNG.
- Kontrollet e mësuesit: bllokimi ose zhbllokimi i një telefoni ose i të gjithëve, heqja e një telefoni, ekran i plotë, mbajtja e ekranit të ndezur, mbyllja e seancës. Një telefon që shkëputet dhe rikthehet rimerr emrin dhe ngjyrën e tij.
- Çdo pajisje ka gjuhën e vet (tetë) dhe pamjen e vet: të çelët ose të errët, kontrast i lartë, tekst i madh.
- Një API miniaplikacionesh dhe një model i dokumentuar lejesh (`docs/widget-api.md`, `docs/sandbox.md`): një veprimtari e re është një përshkrues në `data/widgets/` plus një skript në `widgets/`.
- Mbështetje për tastierën dhe lexuesit e ekranit, zona të mëdha prekjeje, një paraqitje për ekranet e ngushta të telefonave; pa gjurmim, pa llogari, funksionon pa internet.
- Mund të instalohet si aplikacion dhe është i disponueshëm pa internet pas vizitës së parë kur shërbehet përmes HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet e nuk dërgohet). Kur hapet nga një skedar i shkarkuar, funksionon njësoj, pa instalim.

## Si funksionon

- `node scripts/build.mjs` monton `index.html` e vetëm nga `src/` (`engine.mjs` për logjikën e pastër, `ui.js` për ndërfaqen, `sandbox.js` për kodin që ekzekutohet brenda një kornize, `i18n.mjs`, `app.css`, `sandbox.css`) dhe nga `widgets/`; `--check` verifikon që faqja përputhet me burimet, përfshirë hash-in e çdo miniaplikacioni.
- Projektori është autoriteti: një telefon dërgon kërkesa, dhe projektori kontrollon versionin e protokollit, emrat, identifikuesit e miniaplikacioneve, madhësitë e mesazheve, shpeshtësitë dhe lejet para se të përdorë ndonjë gjë (`docs/protocol.md`). Votat, përgjigjet dhe pikët mbeten te projektori.
- Çdo veprimtari ekzekutohet në `<iframe sandbox="allow-scripts" srcdoc>`: pa origjinë (origin), me politikën `default-src 'none'`, një kanal privat mesazhesh dhe vetëm lejet që përmend përshkruesi i saj; vetë faqja nuk lejon asnjë kërkesë rrjeti (`docs/sandbox.md`).
- Telefonat dhe projektori komunikojnë përmes kanaleve të të dhënave WebRTC që çiftohen me dorë (korniza QR ose tekst i ngjitur); asgjë nuk kalon nëpër server dhe, nëse nuk jepni një server STUN, asnjë kërkesë nuk del nga rrjeti lokal.
- `npm test` kontrollon motorin, kufijtë e protokollit, importuesin e kuizeve, miniaplikacionet, përkthimet e ndërfaqes dhe të miniaplikacioneve, skedarët PWA dhe dokumentacionin; testi në shfletues i qendrës (`tests/proiector.test.mjs`) e hap faqen në shfletues të vërtetë Chromium me lidhje të vërteta WebRTC, një miniaplikacion armiqësor dhe telefona armiqësorë. Zhvillimi kërkon Node.js 24 ose më të ri; vetë faqja kërkon një shfletues me ES2017 dhe kanale të dhënash WebRTC.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kompletit të përbashkët (`pwa` te `src/app.json`); `--check` i verifikon edhe ato, dhe `npm test` kontrollon që manifesti, versioni i service worker-it dhe CSP-ja të përputhen me faqen.

## Kufizimet

- Alfa: asnjë telefon ose tablet i vërtetë, dhe asnjë shfletues përveç Chromium, nuk e ka ekzekutuar; gjithçka u provua në Chromium me lidhje të vërteta WebRTC në një makinë të vetme (`docs/compat.md`).
- Si parazgjedhje çiftimi funksionon vetëm në të njëjtin rrjet lokal. Një server STUN që jepni mund ta lejojë edhe ndërmjet rrjeteve (nuk u provua këtu), por nuk ka rele (TURN), kështu që Wi-Fi për mysafirë që izolon pajisjet, VPN-të dhe shumë rrjete shkollore, ndërmarrjesh dhe celulare mund ta bllokojnë prapë. Çdo telefon ka nevojë për shkëmbimin e vet të kodeve, kështu që shtimi i një klase të tërë zgjat disa minuta.
- Çiftimi i shfaq secilës pajisje adresën IP të tjetrës (dritarja e dialogut pyet më parë). Kanali është i enkriptuar, por identiteti i pajisjes tjetër nuk verifikohet: çiftoni vetëm në dhomën tuaj.
- Rëra e izoluar (sandbox) nuk e ndalon një veprimtari armiqësore të ngrijë kornizën e vet (në disa shfletues, gjithë skedën), dhe një veprimtari mund ta përdorë kanalin e vet privat deri në kufijtë e tij. Shtoni vetëm veprimtari që burimin e të cilave e keni lexuar (`docs/sandbox.md`).
- Kuizi lexon skedarë JSON, tekst të thjeshtë dhe CSV. Formati „Undava“ i kërkuar në planin e parë nuk u gjet i dokumentuar askund dhe nuk është provuar me skedarë të vërtetë Undava (`docs/quiz-format.md`).
- Midis seancave një pajisje ruan vetëm cilësimet e veta (emri, kontrasti i lartë, teksti i madh) dhe grupet e kuizit që zgjidhni t'i ruani; rezultatet, shënimet dhe vizatimet nuk ruhen nëse nuk i shkarkoni. Një projektor që e ringarkon faqen e mbyll seancën dhe telefonat duhet të çiftohen përsëri.
- Një seancë mban deri në 30 telefona, gjë që e imponon motori; testet në shfletues përdorën më së shumti tri lidhje të vërteta.
- Ndërfaqja dhe veprimtaritë ekzistojnë në tetë gjuhë; ato në frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht u përkthyen me softuer dhe nuk janë shqyrtuar nga folës amtarë.

## Kontribuoni në 5 minuta

1. Bëni fork të këtij depoje.
2. Kopjoni `data/widgets/example.json` te `data/widgets/<id>.json` dhe ndryshojeni (skema te `schema.json`), pastaj ekzekutoni `python scripts/validate.py`.
3. Shkruani `widgets/<id>/index.js` (shihni `docs/widget-api.md`): `export function mount(container, api)` dhe `strings` në të tetë gjuhët.
4. Provoni funksionet e pastra te `test/widgets.test.mjs`, pastaj ekzekutoni `npm test` dhe `node scripts/build.mjs`.
5. Hapni një pull request me `index.html` të rigjeneruar.

## Detyra të mira për fillim

Shihni `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat e kontribuara: tregoni burimin e tyre; ato lëshohen nën të njëjtën licencë, përveç nëse skedari thotë ndryshe.

## Mbështetja

Nëse ky projekt është i dobishëm, mund të më [blini një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoni veten me `@all-contributors please add @you for data` në pull request-in tuaj.
