Ecf           | MAGELLAN
------------- | --------
`CourseTypes` | Unterrichtsarten

## Zuordnung der Felder

Ecf          | Typ   | MAGELLAN
------------ | ----- | --------
Id           | text  | -
Code         | text  | Kürzel
InternalCode | text  | Schluessel
Name         | text  | Bezeichnung

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist der Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Schluessel`, `Bezeichnung`
