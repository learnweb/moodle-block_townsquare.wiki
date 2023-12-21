Woche 01.01.2024 - 07.01.2024:
// Weihnachtsferien

Woche 25.12.2023 - 31.12.2023:
// Weihnachtsferien

Woche 18.12.2023 - 24.12.2023:
- Support auf Core-Plugins beschränkt
- Filterung stark verbessert mit Nutzung von core-funktionen
- Plugin Struktur/Logik des Zusammenspiels von Events-Controller-Letters verbessert
- Letzte Code-Review Anpassungen
- Beginn der Modularisierung von Townsquare - Zusätzliche Letter zu den Core-Letter werden von Subplugins realisiert

Woche 11.12.2023 - 17.12.2023:
- Anpassungen aus dem Code Review implementiert
- Activity completions und basic letters sind nun informativer (language strings verbessert)
- Datenbankaufrufe bei postletters reduziert

Woche 04.12.2023 - 10.12.2023:
- Anpassungen aus dem Code Review implementiert
- Experimentieren mit anderen Arten der Contentfilterung

Woche 27.11.2023 - 03.12.2023:
- Code cleaning, kleinere Fehler behoben
- Links in einer postletter messege sind anklickbar
 
Woche 20.11.2023 - 26.11.2023:
- PHP-Unit Tests für calendarevents und postevents abgeschlossen
- Coding style verbessert

Woche 13.11.2023 - 19.11.2023:
- Scrollfunktion hinzugefügt (infinit scrolling) mit CSS
- Dark Mode unterstützung
- Texte mit Linebreaks werden besser dargestellt
- Erste PHP-Unit Tests für postevents

Woche 04.11.2023 - 12.11.2023:
- SQL queries für posts und calendarevents wurden parametrisiert, um das Einfügen von Parametern über strings zu vermeiden:
  Beispiel: "WHERE timestart > " . $timestart . " -> "WHERE timestart > :timestart" 

Woche 30.10.2023 - 03.11.2023:
- Beheben von Fehlern, die beim Testen mit Livedaten auftreten. Unter anderem wurde der Aufruf für calendarevents selbst erstellt:
   SELECT e.id, e.name, e.courseid, e.groupid, e.userid, e.modulename, e.instance, e.eventtype, e.timestart, e.visible
   FROM {event} e LEFT JOIN {modules} m ON e.modulename = m.name
   WHERE (e.timestart >= " . $timestart . " OR e.timestart+e.timeduration > " . $timestart . " )
       AND e.timestart <= " . $timeend . "
       AND e.courseid IN (" . implode(',', $courses) . " )
       AND (e.modulename NOT LIKE '" .'0'. "' AND e.name NOT LIKE '" .'0'. "' AND e.eventtype NOT LIKE '" .'0'. "' )
       AND ( e.instance != 0 AND e.userid != 0 AND e.visible = 1) 
   ORDER BY e.timestart DESC;

Woche 23.10.2023 - 29.10.2023:
- Hinzufügen eines "Orientierungsmarker" an dem aktuellen Tag, sodass zukünftige und vergangene Letters bildlich getrennt werden können
  - erlaubt Sprung an den aktuellen Tag falls dies irgendwann vorgesehen ist
- Tests des calendarevents-branch mit echten Daten

Woche 16.10.2023 - 22.10.2023:
- classes/letter/letter.php: Jeder Letter speichert jetzt eine <em>letterid</em>, die vom controller gesetzt wird. Mit der Letterid kann Javascript letter nicht nur an der html-klasse erkennen, sondern anhand der ID einzeln ansprechen.
- classes/lettercontroller.php: Ein index wurde hinzugefügt beim erstellen der Letter.
- templates/"alle lettertemplates": hinzufügen der letterid
- amd/src: Javascript kann jetzt Texte auf länge prüfen und bei Bedarf mit cutString() am Ende eines Wortes kürzen. Zusätzlich wird ein "Show more" Button (es ist ein wahrheit ein html-span, der klickbar ist) verwaltet. Diese "Button" wird nur angezeigt wenn der Text gekürzt wurde und auf wunsch den vollen Text aus/einklappt

Woche 9.10.2023-15.10.2023:
- classes/letter/postletter.php: Ein Postletter ruft zu einem Post das Profilbild des Authors ab (außer natürlich wenn der Post anonym ist)
- Anderungen in den templates der letters

***