Entwicklungsbranch: feature/userpreferences

Ziel des Branches:
- Inhalte von Townsquare sollen vom Benutzer gefiltert werden können. Zu den Filtern gehört das ein Kurs-, ein Zeit- und ein Letterfilter. Der Kursfilter wird durch Checkboxes implementiert und jeder in Townsquare anzeigbare Kurs bekommt eine Checkbox. Der Zeitfilter wird durch Radiobuttons implementiert und der Nutzer kann verschiedene Zeiträume in der Vergangenheit und Zukunft angeben, in denen er Inhalte sehen will. Der Letterfilter filtert nach der Art der Benachrichtigung (Posts oder nur deadlines etc.)
- Die Filter sollen für kommende Sitzungen in der Datenbank gespeichert werden.

Erreichte Funktionalität:
- Filter mit Javascript, die den Content filtern, in dem die verschiedenen Filter unabhängig ein Letter als "zulässig" markieren. Ein Controller, der auch in Javascript geschrieben ist, zeigt dann nur Inhalte an, die von allen Filtern als "zulässig" markiert worden sind.
- Zeit und Letterfilter werden in einer Datenbank gespeichert. Dazu ruft ein Javascript-Modul über AJAX einen selbst geschriebenen Web-service auf, der eine PHP-Funktion ausführt, die dann die Einstellungen in der Datenbank speichern kann).
- Es gibt ein neues Seitenpanel, wo der Benutzer die Filter bedienen kann.
- Der Systemadmin kann die Farben der Inhalte von Townsquare bei der Installation anpassen.

Erstellte Funktionen und Dateien:

    Javascript:
    - amd/src/coursefilter.js 
    - amd/src/filtercontroller.js   (Zeigt Inhalte je nach Einstellung der Filter an)
    - amd/src/letterfilter.js
    - amd/src/timefilter.js
    - amd/src/usersettings_save.js  (Speichert Filtereinstellungen in Datenbank und führt bereits gespeicherte Einstellungen auf die Filter aus

    PHP:
    - classes/privacy/provider.php  (Klasse, um Nutzerdaten zu exportieren und bei Bedarf zu löschen, ist Pflicht bei Plugins mit Datentabellen)
    - db/install.xml                (Definition der Datenbanktabelle)
    - db/services.php               (Definition der Web-services, die Javascript aufrufen kann)
    - db/upgrade.php
    - externallib.php               (Klasse mit Funktion des Web-service. Enthält die Funktion, um Einstellungen in der Datenbank zu speichern).
    - tests/externallib_test.php
    - tests/privacy/provider_test.php
    - lib.php
    - locallib.php                  (Enthält Funktion, um ausgewählte Farben zu speichern.)
    - settings.php                  (Seite, um Farben anzupassen)

    Mustache:
    - templates/sidepanel.mustache

***
Derzeitiger Entwicklungsbranch: feature/subplugins

Ziel des Branches:
- Townsquare soll modularisiert werden (siehe Ausblick - Branch feature/subplugins). Dazu muss eine Schnittstelle gebaut werden, damit der Entwicklungen von Subplugins für Townsquare beginnen kann. - Dazu - Dazu müssen Anforderungen und Funktionen für ein Subplugin definiert werden.
- Townsquare muss subplugins installieren können und bei der Erstellung des Inhalts die Letter von Subplugin sammeln. 

Erreichte Funktionalität:
- neues Plugin [local_townsquaresupport](https://github.com/learnweb/moodle-local_townsquaresupport), das Subplugins unterstützt. Townsquare ruft eine Funktion des Plugins auf, um an alle Subpluginevents zu kommen
- neue Subplugins, die mehr Inhalt bereitstellen

***