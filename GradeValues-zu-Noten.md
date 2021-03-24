Ecf           | MAGELLAN
------------- | --------
`GradeValues` | Noten

## Zuordnung der Felder

Ecf           | Typ     | MAGELLAN
------------- | ------- | --------
Id            | text    | -
Code          | text*   | Notenkuerzel
Name          | text    | Bezeichnung
Value         | number* | Notenwert
GradeSystemId | text*   | Notenart

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist der Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Bezeichnung, Notenwert, Notenart`

## Besonderheiten

Ist das Feld `Notenart` nicht im Quellformat vorhanden wird der Standardwert `0 = Noten` genommen.