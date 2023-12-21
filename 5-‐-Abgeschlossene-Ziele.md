### Feature: calendarevents

Ziel des Branches:
- Grundsätzliche Struktur des Plugins festlegen
- Die Events und Posts sammeln und anzeigen können
- Grundsätzliches Design festlegen

Erreichte Funktionalitäten:
- Events werden gesammelt und als "Letters" gespeichert. Letters werden kategorisiert nach postletter (Forum-/Moodleoverflowposts), activitycompletionletter (Aufgaben die abgeschlossen werden sollen) und basicletter (Allgemeine Benachrichtigung). Dabei werden Events nur von den Core-plugins unterstützt
- Mit Mustache ist die visuelle Struktur des Plugins und aller derzeitigen Letterkategorien festgelegt und lässt sich anzeigen
- Mit dem Javascriptmodul "postletter.js" werden post mit zu langem Text automatisch eingeklappt, wobei Nutzer den Text selbst wieder aus/einklappen können
- Mit CSS wird das Design umgesetzt: alle Letter haben ein einheitliches Design und sind farblich unterscheidbar. Gibt es sehr viele Elemente, so lässt durch den Block scrollen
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


***