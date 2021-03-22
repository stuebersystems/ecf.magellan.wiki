Ecf                | MAGELLAN
------------------ | --------
`ForeignLanguages` | Faecher
`Subjects`         | Faecher

## Zuordnung der Felder

Ecf          | Typ    | MAGELLAN
------------ | ------ | --------
Id           | text   | -
Code         | text*  | Kürzel
Name         | text   | Bezeichnung
-            | number | Kategorie

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist der Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Bezeichnung`

## Besonderheit

`ForeignLanguages` werden als Fächer mit der `Kategorie` 0 = Fremdsprachen importiert.
