Ecf                | MAGELLAN
------------------ | --------
`AchievementTypes` | Leistungsarten

## Zuordnung der Felder

Ecf      | Typ     | MAGELLAN
-------- | ------- | --------
Id       | text    | -
Code     | text    | Kürzel
Name     | date*   | Bezeichnung
Category | number* | Art


## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist der Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Bezeichnung`

## Besonderheiten

Ist das Feld `Art` nicht im Quellformat vorhanden wird der Standardwert `0 = Schriftlich` genommen.