# Proiector fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.2.1 · Novissime renovatum: 2026-11-22

🌐 https://proiector-fara-frontiere.chiuta.ro

> Telephona scholae in communem velamen per localem WebRTC converte – sine servo, cum instrumentis additicis.

Trade-free (sine mercatura): sine vestigiis, sine publicitate, sine rationibus, sine rete operatur.

## Status

Alpha, usui apta: pagina proiectoris et quinque actiones (horologium, suffragium, quaestionarium, schedulae adhaesivae, tabula) in uno `index.html` operantur: eum in instrumento magistri aperi, telephona per QR aut codicem textualem adde, sine servo et sine ratione. Actiones in cancellis separatis currunt. Quae probata non sunt (telephona vera, navigatra praeter Chromium, Wi-Fi verum) infra et in `docs/compat.md` enumerantur.

## Quid faciat

- Duo munera in una pagina: ad proiectorem (velamen commune ostendit et actiones regit) et ut telephonum (se adiungit et participat). Una sessio ad triginta telephona capit.
- Copulatio sine servo: unumquodque telephonum cum proiectore copulatur codice permutato, ut tabulae QR, imago codicis aut textus inditus; sine ratione, sine servo signalium, sine vestigiis. Per defaltam nihil e rete locali exit.
- Quinque actiones: horologium retrogradum; suffragium cum columnis vivis et CSV exitus; quaestionarium (tabulae quaestionum ut JSON, textus simplex aut CSV, praemium celeritatis, tabula punctorum, CSV punctorum, ad quinque copias in instrumento servatas) in quo recta responsio in proiectore manet donec reveletur; schedulae adhaesivae ex omni telephono cum exportatione textus; tabula cum uno colore pro telephono et exportatione PNG.
- Instrumenta magistri: unum telephonum aut omnia claudere vel aperire, telephonum removere, velamen plenum, velamen accensum tenere, sessionem finire. Telephonum quod excidit et redit nomen et colorem suum recipit.
- Unumquodque instrumentum linguam suam (octo) et speciem suam habet: lucidam aut obscuram, magnum contrastum, litteras magnas.
- API instrumentorum et exemplar permissionum documentatum (`docs/widget-api.md`, `docs/sandbox.md`): nova actio est unum descriptorium in `data/widgets/` et unum scriptum in `widgets/`.
- Auxilium claviaturae et lectorum velaminis, areae tactus magnae, dispositio velaminum telephonorum angustorum; sine vestigiis, sine rationibus, sine rete operatur.
- Ut applicatio installari potest et post primam visitationem sine rete praesto est, cum per HTTPS praebetur (service worker paginam servat; nihil aliud servatur aut mittitur). Ex tabella deposita apertum eodem modo operatur, sine installatione.

## Quomodo operetur

- `node scripts/build.mjs` unum `index.html` ex `src/` componit (`engine.mjs` pro logica pura, `ui.js` pro interfacie, `sandbox.js` pro codice qui intra cancellum currit, `i18n.mjs`, `app.css`, `sandbox.css`) et ex `widgets/`; `--check` verificat paginam fontibus congruere, hash cuiusque instrumenti inclusum.
- Proiector est auctoritas: telephonum petitiones mittit, et proiector versionem protocolli, nomina, identificatores instrumentorum, magnitudines nuntiorum, frequentias et permissiones examinat antequam quidquam adhibet (`docs/protocol.md`). Suffragia, responsa et puncta in proiectore manent.
- Quaeque actio in `<iframe sandbox="allow-scripts" srcdoc>` currit: sine origine (origin), cum norma `default-src 'none'`, uno canali nuntiorum privato et solis permissionibus quas descriptorium eius enumerat; ipsa pagina nullam petitionem retialem permittit (`docs/sandbox.md`).
- Telephona et proiector per canales datorum WebRTC colloquuntur, qui manu copulantur (tabulae QR aut textus inditus); nihil per servum transit et, nisi servum STUN inseris, nulla petitio e rete locali exit.
- `npm test` machinam, fines protocolli, importatorem quaestionariorum, instrumenta, translationes interfaciei et instrumentorum, tabellas PWA et documentationem examinat; probatio centri in navigatro (`tests/proiector.test.mjs`) paginam in navigatris Chromium veris aperit, cum nexibus WebRTC veris, instrumento hostili et telephonis hostilibus. Evolutio Node.js 24 aut recentius postulat; ipsa pagina navigatrum cum ES2017 et canalibus datorum WebRTC postulat.
- `manifest.webmanifest`, `sw.js` et icones per `node scripts/build.mjs` producuntur per instrumentarium commune (`pwa` in `src/app.json`); `--check` etiam ea verificat, et `npm test` examinat ut manifestum, versio service worker et CSP cum pagina congruant.

## Fines

- Alpha: nullum telephonum aut tabella vera, et nullum navigatrum praeter Chromium, eam cucurrit; omnia in Chromium cum nexibus WebRTC veris in una machina probata sunt (`docs/compat.md`).
- Per defaltam copulatio in eodem rete locali tantum operatur. Servus STUN quem inseris eam inter retia fortasse permittit (hic non probatum), sed nullus transmissor (TURN) est, itaque Wi-Fi hospitum quod instrumenta separat, VPN-ae et multa retia scholarum, societatum et telephonorum mobilium adhuc eam impedire possunt. Unumquodque telephonum suam permutationem codicum requirit, itaque totam classem addere paucas minutas durat.
- Copulatio cuiusque instrumenti inscriptionem IP alteri ostendit (dialogus prius rogat). Canalis cryptatus est, sed identitas alterius instrumenti non verificatur: in conclavi tuo tantum copula.
- Cista harenaria (sandbox) actionem hostilem non prohibet quominus cancellum suum congeletur (in quibusdam navigatris totam tabulam), et actio canali suo privato usque ad fines eius uti potest. Eas tantum actiones adde quarum fontem legisti (`docs/sandbox.md`).
- Quaestionarium tabellas JSON, textus simplicis et CSV legit. Forma „Undava“ in primo consilio petita nusquam documentata inventa est neque cum tabellis Undava veris probata (`docs/quiz-format.md`).
- Inter sessiones instrumentum sola sua ipsius ornamenta (nomen, magnum contrastum, litteras magnas) et copias quaestionariorum quas servare eligis retinet; eventus, schedulae et picturae non servantur nisi eas deponis. Proiector qui paginam renovat sessionem finit et telephona denuo copulanda sunt.
- Una sessio ad triginta telephona capit, quod machina imponit; probationes in navigatro tres nexus veros ad summum adhibuerunt.
- Interfacies et actiones in octo linguis exstant; Francogallica, Italica, Hispanica, Lusitana, Germanica et Hungarica programmate translatae sunt neque a natis loquentibus recognitae.

## Confer in quinque minutis

1. Hoc repositorium furca (fork).
2. `data/widgets/example.json` in `data/widgets/<id>.json` transcribe et eum muta (schema in `schema.json`), deinde `python scripts/validate.py` curre.
3. Scribe `widgets/<id>/index.js` (vide `docs/widget-api.md`): `export function mount(container, api)` et `strings` in omnibus octo linguis.
4. Functiones puras in `test/widgets.test.mjs` proba, deinde `npm test` et `node scripts/build.mjs` curre.
5. Pete ut mutationes recipiantur (pull request) cum `index.html` regenerato.

## Bona prima munera

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data collata: fontem eorum indica; sub eadem licentia eduntur, nisi tabella aliter dicit.

## Auxilium

Si hoc propositum utile est, potes mihi [potionem cafeae emere](https://buymeacoffee.com/echo.of.the.strings).

## Collaboratores

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Te ipsum adde per `@all-contributors please add @you for data` in tua petitione (pull request).
