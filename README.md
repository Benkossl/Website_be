# Familienchronik – Stammbaum

Eine kleine, browserbasierte Anwendung zum Erstellen und Verwalten eines Stammbaums. Es werden keine Installation und kein Server benötigt.

## Start

Öffnen Sie `index.html` in einem aktuellen Browser. Fügen Sie Personen hinzu und ordnen Sie ihnen Vater, Mutter und Partner/in zu. Änderungen erscheinen direkt in der nach Generationen sortierten Übersicht.
Zum Navigieren im Stammbaum halten Sie das Mausrad gedrückt und ziehen die Ansicht in die gewünschte Richtung. Mit dem Mausrad können Sie außerdem innerhalb des Stammbaums scrollen.
Für jede Person kann ein Geschlecht angegeben werden. Verpartnerte Personen stehen nebeneinander in derselben Generation; bei bekanntem männlichem Geschlecht steht diese Person links.
Datumsangaben werden im Format Tag.Monat.Jahr (zum Beispiel `29.11.2026`) eingegeben.
Zu jeder Person können benannte HTTP- oder HTTPS-Links hinzugefügt werden.
Außerdem lassen sich Bilder in zwei Kategorien hinzufügen: „Bilder im Stammbaum“ werden auf der Personenkarte angezeigt; „Weitere Bilder“ erscheinen dort als Links mit dem jeweiligen Bildnamen und lassen sich so öffnen. Im Bearbeitungsfenster können sie ebenfalls über die Vorschau geöffnet werden. Beide Kategorien unterstützen PNG, JPEG, WebP und GIF bis maximal 1 MB pro Bild. Die Bilder werden lokal gespeichert und sind im JSON-Backup enthalten.
Eltern-Kind-Verbindungen werden als durchgezogene Linien dargestellt, Verbindungen zwischen Partnern gestrichelt. Beim Zuordnen eines Vaters oder einer Mutter wird der Elternteil zunächst direkt vor der Person eingeordnet. Die Generation bleibt manuell änderbar, indem Sie die Karte in den gewünschten Generationenbereich ziehen; bei verpartnerten Personen wird die Partnerperson mitverschoben. Die Kartenreihenfolge richtet sich nach den Kindern: einzelne Eltern werden über ihren jeweiligen Kindern ausgerichtet, Elternpaare über der Mitte ihrer Kinder. Der Baum wird dabei so verschoben, dass keine Karte links aus dem sichtbaren Inhaltsbereich rutscht.

Die Daten werden im lokalen Browserspeicher auf diesem Gerät abgelegt und nicht an einen Server übertragen. Sie bleiben beim erneuten Öffnen im selben Browser erhalten. Löschen der Browserdaten kann auch die gespeicherten Einträge entfernen.

## Export

- **Stammbaum sichern:** „Stammbaum sichern“ lädt ein JSON-Backup herunter, das sich über „Stammbaum importieren“ wiederherstellen lässt. Der Import ersetzt nach Bestätigung die aktuell gespeicherten Einträge.
- **PDF:** „Als PDF drucken“ öffnet den Druckdialog des Browsers. Wählen Sie dort „Als PDF speichern“.
- **Word:** „Word exportieren“ erstellt eine Word-kompatible `.doc`-Datei mit den Personendaten und Familienbeziehungen.
- **Excel:** „Excel exportieren“ erstellt eine Excel-kompatible `.xls`-Datei mit einer Zeile pro Person.

Bei Word- und Excel-Export werden Personendaten als tabellarische Liste exportiert. Der Export ist erst verfügbar, wenn mindestens eine Person eingetragen ist.
