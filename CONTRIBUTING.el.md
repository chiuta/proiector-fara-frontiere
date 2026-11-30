# Συνεισφορά — Proiector fără frontiere

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · **Ελληνικά** · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Έκδοση: 0.2.1 · Τελευταία ενημέρωση: 2026-11-20

1. Κάντε fork αυτό το αποθετήριο.
2. Αντιγράψτε το `data/widgets/example.json` στο `data/widgets/<id>.json` και επεξεργαστείτε το (σχήμα στο `schema.json`), έπειτα εκτελέστε `python scripts/validate.py`.
3. Γράψτε το `widgets/<id>/index.js` (βλ. `docs/widget-api.md`): `export function mount(container, api)` και `strings` και στις οκτώ γλώσσες.
4. Δοκιμάστε τις καθαρές συναρτήσεις στο `test/widgets.test.mjs`, έπειτα εκτελέστε `npm test` και `node scripts/build.mjs`.
5. Ανοίξτε ένα pull request με το αναδημιουργημένο `index.html`.

## Κανόνες

- Μία δραστηριότητα = ένας περιγραφέας (`data/widgets/<id>.json`) + ένα widget (`widgets/<id>/index.js`) + δοκιμές.
- Να παραθέτετε πάντα πηγή.
- Συνεισφέρετε μόνο υλικό που μπορείτε νόμιμα να μοιραστείτε (χωρίς αντιγραμμένο κείμενο υπό πνευματικά δικαιώματα).
- Να είστε ευγενικοί: βλ. Κώδικα Δεοντολογίας.

## Προσθήκη δραστηριότητας

1. Προσθέστε το `data/widgets/<id>.json` (ξεκινήστε από το `data/widgets/example.json`· σχήμα στο `schema.json`) και εκτελέστε `python scripts/validate.py`. Το `id`, το όνομα αρχείου, ο κατάλογος κάτω από το `widgets/` και το `entry` πρέπει να συμφωνούν. Απαριθμήστε τα λιγότερα `permissions` που δουλεύουν: `none`, `drawing`, `storage` ή `download`· τα `camera` και `microphone` είναι δεσμευμένα και απορρίπτονται (βλ. `docs/sandbox.md`).
2. Γράψτε το `widgets/<id>/index.js` ως ενότητα ES (σύνταξη ES2017, χωρίς imports) με `export function mount(container, api)` και `export const strings` και στις οκτώ γλώσσες (βλ. `docs/widget-api.md`). Χωρίς δίκτυο, χωρίς αποθήκευση προγράμματος περιήγησης, χωρίς `parent`, χωρίς `eval`, χωρίς HTML χτισμένο από κείμενο: το `npm test` τα απορρίπτει, και ο builder απορρίπτει τα `<!--`, `<script` και `</script` στην πηγή.
3. Αντιμετωπίστε κάθε μήνυμα από τηλέφωνο ως αναξιόπιστο: ελέγξτε τύπους, εύρη και μήκη στον προβολέα, κρατήστε εκεί τις σωστές απαντήσεις και τις βαθμολογίες, και στείλτε στα τηλέφωνα μόνο ό,τι χρειάζονται. Μια αλλαγή στη μορφή ενός μηνύματος ή σε ένα όριο στο `src/engine.mjs` σημαίνει αύξηση του `PROTO` και ενημέρωση του `docs/protocol.md` (μια δοκιμή συγκρίνει τον πίνακά του με τον κώδικα).
4. Διαμορφώστε το widget στο `widgets/<id>/style.css` με δικό σας πρόθεμα κλάσης και τις μεταβλητές θέματος. Κρατήστε στόχους αφής τουλάχιστον 44 pixel, ορατή εστίαση, ετικέτα για κάθε στοιχείο ελέγχου και ζωντανές ανακοινώσεις (`api.announce`) για ό,τι αλλάζει στην οθόνη· ελέγξτε την υψηλή αντίθεση και το μεγάλο κείμενο.
5. Γράψτε δοκιμές στο `test/widgets.test.mjs` για τις καθαρές συναρτήσεις που εξάγετε, μόνο με επινοημένα δεδομένα, και εκτελέστε `npm test`.
6. Εκτελέστε `node scripts/build.mjs` και κάντε commit τα αναδημιουργημένα `index.html`, `sw.js` και `app.json` μαζί με τα `src/` και `widgets/`.
