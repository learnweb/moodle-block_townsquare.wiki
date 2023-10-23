Woche 23.10.2023 - 29.10.2023:
- Hinzufügen eines "Orientierungsmarker" an dem aktuellen Tag, sodass zukünftige und vergangene Letters bildlich getrennt werden können
  - erlaubt Sprung an den aktuellen Tag falls dies irgendwann vorgesehen ist

Woche 16.10.2023 - 22.10.2023:
- classes/letter/letter.php: Jeder Letter speichert jetzt eine <em>letterid</em>, die vom controller gesetzt wird. Mit der Letterid kann Javascript letter nicht nur an der html-klasse erkennen, sondern anhand der ID einzeln ansprechen.
- classes/lettercontroller.php: Ein index wurde hinzugefügt beim erstellen der Letter.
- templates/"alle lettertemplates": hinzufügen der letterid
- amd/src: Javascript kann jetzt Texte auf länge prüfen und bei Bedarf mit cutString() am Ende eines Wortes kürzen. Zusätzlich wird ein "Show more" Button (es ist ein wahrheit ein html-span, der klickbar ist) verwaltet. Diese "Button" wird nur angezeigt wenn der Text gekürzt wurde und auf wunsch den vollen Text aus/einklappt

Woche 9.10.2023-15.10.2023:
- classes/letter/postletter.php: Ein Postletter ruft zu einem Post das Profilbild des Authors ab (außer natürlich wenn der Post anonym ist)
- Anderungen in den templates der letters