Ecf        | MAGELLAN
---------- | --------
`Teachers` | tblLehrer

## Zuordnung der Felder

Ecf          | Typ    | MAGELLAN
------------ | ------ | --------
Id           | text   | -
Code         | text*  | Kürzel
Salutation   | text   | Anrede
LastName     | text   | Nachname
FirstName    | text   | Vorname
Gender       | text   | Geschlecht
Birthdate    | date   | Geburtsdatum
AddressLines | text   | Strasse
PostalCode   | text   | PLZ
Locality     | text   | Ort
Email        | text   | Email

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `Kürzel` erkannt. 
Ist dieser Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Anrede, Nachanme, Vorname, Geschlecht, Geburtsdatum, Strasse, PLZ, Ort, Email`
