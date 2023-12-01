Derzeitiger Entwicklungsbranch: feature/calendarevents

Ziel des Branches:
- Grundsätzliche Struktur des Plugins festlegen
- Die Events und Posts sammeln und anzeigen können
- Grundsätzliches Design festlegen

Erreichte Funktionalitäten:
- Events werden gesammelt und als "Letters" gespeichert. Letters werden kategorisiert nach postletter (Forum-/Moodleoverflowposts), activitycompletionletter (Events die abgeschlossen werden können) und basicletter (alles andere was noch keine genauere kategorie hat) 
- Mit Mustache ist die visuelle Struktur des Plugins und aller derzeitigen Letterkategorien festgelegt und lässt sich anzeigen
- Mit dem Javascriptmodul "postletter.js" werden post mit zu langem Text automatisch eingeklappt, wobei User den Text selbst wieder aus/einklappen können
- Mit CSS wird das Design umgesetzt: alle Letter haben ein einheitliches Design und sind farblich unterscheidbar. Gibt es zu viele Elemente, so ist der Block innerhalb scrollbar
- Mit PHPUnit Tests der Calendar- und postevents und des contentcontrollers wird die grundfunktionalität für zukünftige Versionen sichergestellt

Erstellte Funktionen und Dateien:

    Javascript:
    - amd/src/postletter.js

    PHP:
    - classes/letter/letter.php sowie classes/letter/post_letter.php und classes/letter/activitycompletion_letter.php
    - classes/output/renderer.php
    - classes/lettercontroller.php (Zum erstellen der Letters)
    - classes/townsquareevents.php (Zum sammeln aller relevanten Daten)
    - tests/calendarevents_test.php sowie tests/postevents_test.php und tests/contentcontroller_test.php

    Mustache:
    - templates/main.mustache für die Haupstruktur des Plugins
    - templates/basicletter.mustache, templates/postletter.mustache, templates/activitycompletionletter.mustache für das Aussehen eines Letters

    Weitere Dateien für die language Strings u. ä.

Zukunftsaussicht:
- Einrichten einer Datenbank für langfristige Nutzerpräferenzen:
  - Einrichten einer Datenbank, wobei Events dort nicht gespeichert werden, sondern nur präferenzen (für präferenzen müssten aber vielleicht auch Letters gespeichert werden)
  - Privacy Provider
- Filtern von aktuellen Beiträgen mit Javascript (zeig mir nur postletter oder nur activitycompletionletter)