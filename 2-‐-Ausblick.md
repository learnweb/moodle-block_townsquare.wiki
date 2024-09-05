### Nächsten Hauptentwicklungen:
* neuer Branch feature/userpreferences, damit Nutzer ihr "Townsquare" individualisieren können
* neuer Branch feature/subplugins, damit weitere Events/Letter von Subplugins realisiert/erstellt werden


***

### Branch feature/userpreferences:
* User soll festlegen können, ob er eine oder mehrere Kategorien an Beiträgen nicht mehr angezeigt werden können (Nur aus bestimmten Kursen/Zeitraum/Letterkategorie). Diese Präferenz soll mit Javascript direkt umgesetzt werden können als auch für kommende Sitzungen in einer Datenbank gespeichert werden können wenn gewollt.

### Branch feature/subplugins:
* Der größte Teil des Programmieraufwands ist für Townsquare die Zusammensetzung und Filterung der Events. Jedes Plugin kann theoretisch Events erstellen die in der Moodle-Datenbank stehen. Dabei sind nicht alle Events für jeden Nutzer von Bedeutung oder sollten von jeden Benutzer gesehen werden. Beispiel: Das "Assign"-Plugin kann daran erinnern, wann eine Aufgabe abzugeben ist und wann sie korrigiert werden sollen. Beide Events stehen erstmal ohne Nutzerbezug in der Datenbank, sodass Townsquare herausfinden muss, ob der derzeitige Nutzer die Aufgabe abzugeben hat oder sie korrigiert.
Da es in jeder Moodle-Instanz verschiedene Plugins gibt kann Townsquare nicht für alle in der Datenbank bestehenden Events garantieren, dass sie für den Nutzer relevant sind. Deshalb wird Townsquare nur die Events von Core-Plugins unterstützen. Damit andere Plugins auch im Townsquare zu sehen sind, können Subplugins erstellt werden. Diese Filtern ihre Events, sammeln alle wichtige Informationen für einen Letter und geben diesen dann an Townsquare weiter.

***