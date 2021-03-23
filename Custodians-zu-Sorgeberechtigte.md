Ecf          | MAGELLAN
------------ | --------
`Custodians` | Sorgeberechtigte

## Zuordnung der Felder

Ecf             | Typ    | MAGELLAN
--------------- | ------ | --------
Id              | text*  | GUIDExtern
LastName        | text   | Nachname
FirstName       | text   | Vorname
AddressLines    | text   | Strasse
PostalCode      | text   | PLZ
Locality        | text   | Ort
Email           | text   | Email
HomePhoneNumber | text   | TelefonPrivat

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `GUIDExtern` erkannt. 
Ist dieser Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Nachanme, Vorname, Strasse, PLZ, Ort, Email, TelefonPrivat`
