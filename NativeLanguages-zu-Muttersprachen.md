Ecf               | MAGELLAN
----------------- | --------
`NativeLanguages` | Muttersprachen

## Zuordnung der Felder

Ecf          | Typ    | MAGELLAN
------------ | ------ | --------
Id           | text   | -
Code         | text*  | Kürzel
Name         | text   | Bezeichnung

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist der Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Bezeichnung`
