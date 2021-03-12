Ecf           | MAGELLAN
------------- | --------
`SchoolTerms` | Zeitraeume

## Zuordnung der Felder

Ecf       | Typ     | MAGELLAN
--------- | ------- | --------
Code      | text*   | Bezeichnung
Name      | text    | Ausdruck1, Ausdruck2
ValidFrom | date*   | Von
ValidTo   | date*   | Bis
Section   | number* | Art

## Erkennung und Unterscheidung

Ein Datensatz wird anhand der Werte `Von` und `Bis` erkannt. 
Sind diese Werte in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Bezeichnung, Ausdruck1, Ausdruck2, Art`