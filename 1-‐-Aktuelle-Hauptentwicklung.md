Derzeitiger Entwicklungsbranch: feature/calendarevents

Ziel des Branches:
- Grundsätzliche Struktur des Plugins festlegen
- Die Events und Posts sammeln und anzeigen können
- Grundsätzliches Design festlegen

Erreichte Funktionalitäten:
- Events werden gesammelt und als "Letters" gespeichert. Letters werden kategorisiert nach postletter (Forum-/Moodleoverflowposts), activitycompletionletter (Events die abgeschlossen werden können) und basicletter (alles andere was noch keine genauere kategorie hat) 
- Mit Mustache ist das Design des Plugins und aller derzeitigen Letterkategorien festgelegt und lässt sich anzeigen
- Mit dem Javascriptmodul "postletter.js" werden post mit zu langem Text automatisch eingeklappt, wobei User den Text selbst wieder aus/einklappen können

Erstellte Funktionen und Dateien:

    Javascript:
    - amd/src/postletter.js

    PHP:
    - classes/letter/letter.php sowie classes/letter/post_letter.php und classes/letter/activitycompletion_letter.php
    - classes/output/renderer.php
    - classes/lettercontroller.php (Zum erstellen der Letters)
    - classes/townsquareevents.php (Zum sammeln aller relevanten Daten)

    Mustache:
    - templates/main.mustache für die Haupstruktur des Plugins
    - templates/basicletter.mustache, templates/postletter.mustache, templates/activitycompletionletter.mustache für das Aussehen eines Letters

    Weitere Dateien für die language Strings u. ä.

Fehlende Komponenten/ Fehler:
- Bei allen "activity completions" verschwindet der Letter nicht, wenn die Aufgabe als erfüllt betrachtet ist. Das liegt daran, dass in der Datenbank "mdl_event" das Event vom Plugin nicht entfernt ist, obwohl ein User für sich die Aktivität als abgeschlossen betrachten kann
-> activity completions müssen entweder noch einmal extra gefiltert werden ob sie noch relevant für einen Nutzer sind oder Events (calendarevents im genauen) müssen anders gesammelt werden. Postevents werden in "classes/townsquareevents" eh separat gesammelt, weshalb diese von diesem Fehler ausgeschlossen sind

Zukunftsaussicht:
- Einrichten einer Datenbank für Nutzerpräferenzen:
  - Einrichten einer Datenbank, wobei Events dort nicht gespeichert werden, sondern nur präferenzen (für präferenzen müssten aber vielleicht auch Letters gespeichert werden)
  - Privacy Provider
- Filtern von aktuellen Beiträgen mit Javascript (zeig mir nur postletter oder nur activitycompletionletter)