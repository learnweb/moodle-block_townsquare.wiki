Verschiedenes in der Aktuellen Hauptentwicklung:

Schreiben von phpunit-tests:

2 Dateien:

postsevents_test.php:
- posts aus richtigen kursen
- richtige anzahl an posts
- Anonymität richtig angezeigt
- posts richtig geordnet
- wenn module nicht vorhanden sind (moodleoverflow nicht installiert), sollten keine Fehler passieren
- wenn der kurs gelöscht wird

calendarevents_test.php:
- richtig letters bei eventtypes
- richtige filterung
- richtiger course
- richtige sortierung
- wenn der kurs gelöscht wird
- activity completion implementieren, wenn assign erstellt wird.