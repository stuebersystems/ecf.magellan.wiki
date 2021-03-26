Das Ecf-Tool für MAGELLAN liest Dateien im Ecf-Format aus und importiert diese in eine MAGELLAN-Datenbank (ab Version 8).
Es werden sowohl neue Daten hinzugefügt, als auch bestehende Daten aktualisiert, wenn die Voraussetzungen dafür erfüllt sind.

Die Voraussetzungen basieren auf der Datenlage in den zu importierenden Daten im Efc-Format und der MAGELLAN-Datenstruktur und
variieren nach zu importierender Tabelle, welche auf den folgenden Seiten weiter erläutert werden.

## Legende

Spalte       | Bedeutung
------------ | ---------
Ecf          | Name der Spalte in der Ecf-Kopfzeile, beschreibt die Daten an der Position (Kopfzeile = 1. Zeile in der Datei)
Typ          | Welcher Art (Text, Nummer, Datum, etc.) ist der Wert
Typ*         | Das Sternchen gibt an, dass der Wert (verplichtend!!) vorhanden sein muss
MAGELLAN     | Feld in der MAGELLAN Tabelle in der die Daten geschrieben werden
Beschreibung | Zusätzliche Informationen
