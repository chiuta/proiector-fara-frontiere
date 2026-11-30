# Πρώτα εύκολα issues

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · **Ελληνικά** · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Δοκιμάστε ολόκληρη τη ροή σε πραγματικό iPhone (Safari) και πραγματικό τηλέφωνο Android (Chrome) με τη λίστα ελέγχου στο `docs/compat.md`, και προσθέστε τις γραμμές σας στον πίνακά του
- [ ] Δοκιμάστε τη σύζευξη σε οικιακό δίκτυο, σε Wi-Fi σχολείου ή επισκεπτών που απομονώνει τις συσκευές και σε hotspot κινητού· καταγράψτε τι δουλεύει και τα ακριβή μηνύματα σφάλματος στο `docs/compat.md`
- [ ] Βρείτε ένα πραγματικό αρχείο κουίζ Undava (ή τη δημοσιευμένη προδιαγραφή του) και κάντε τον εισαγωγέα κουίζ να το διαβάζει, με δοκιμή και σημείωση στο `docs/quiz-format.md`
- [ ] Προσθέστε ένα widget «σήκωσε το χέρι»: τα τηλέφωνα μπαίνουν σε ουρά, ο προβολέας δείχνει τη σειρά και αφήνει τον εκπαιδευτικό να καλέσει τον επόμενο (δικαίωμα `none`)
- [ ] Προσθέστε ένα widget exit-ticket: κάθε τηλέφωνο διαλέγει ένα πρόσωπο ή έναν αριθμό από το 1 έως το 5 και μπορεί να προσθέσει σύντομο σχόλιο· ο προβολέας δείχνει τα σύνολα και τα σχόλια, με εξαγωγή CSV
- [ ] Προσθέστε ένα widget δημιουργίας ομάδων: ο προβολέας χωρίζει τα συνδεδεμένα τηλέφωνα σε ομάδες επιλεγμένου μεγέθους, με κουμπί ανακατέματος, και κάθε τηλέφωνο βλέπει την ομάδα του
- [ ] Κουίζ: προσθέστε ένα δεύτερο CSV με την απάντηση κάθε τηλεφώνου σε κάθε ερώτηση, ώστε ο εκπαιδευτικός να βλέπει ποιος έκανε τι λάθος
- [ ] Ελέγξτε τη σελίδα με αναγνώστη οθόνης (NVDA ή VoiceOver) και μόνο με το πληκτρολόγιο, διορθώστε ό,τι δεν ανακοινώνεται ή δεν προσεγγίζεται, και καταγράψτε το αποτέλεσμα στο `docs/compat.md`
- [ ] Ελέγξτε τις μεταφράσεις της διεπαφής και των widgets που γράφτηκαν από μηχανή (fr, de, es, it, pt, hu) και διορθώστε ό,τι δεν θα έλεγε ένας φυσικός ομιλητής
- [ ] Επεκτείνετε τη δοκιμή προγράμματος περιήγησης του hub (`tests/proiector.test.mjs`) σε δέκα ή περισσότερα προσομοιωμένα τηλέφωνα που σχεδιάζουν ταυτόχρονα, και αναφέρετε πόσο αποκρίσιμος μένει ο προβολέας

Δημιουργήστε τα όλα στο GitHub με το `scripts/create_issues.sh` (χρειάζεται το CLI `gh`).
