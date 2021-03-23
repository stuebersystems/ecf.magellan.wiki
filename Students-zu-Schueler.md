Ecf        | MAGELLAN
---------- | --------
`Students` | Schueler

## Zuordnung der Felder

Ecf             | Typ     | MAGELLAN
--------------- | ------- | --------
Id              | text    | GUIDExtern
Code            | text*   | Kürzel
\-              | number* | Status
Salutation      | text    | Anrede
LastName        | text    | Nachname
FirstName       | text    | Vorname
Gender          | text    | Geschlecht
Birthdate       | date    | Geburtsdatum
AddressLines    | text    | Strasse
PostalCode      | text    | PLZ
Locality        | text    | Ort
CountryId       | text    | Land
Email           | text    | Email
HomePhoneNumber | text    | Telefon

## Erkennung und Unterscheidung

Ein Datensatz wird anhand des Wertes `GUIDExtern` erkannt. 
Ist dieser Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Anrede, Nachanme, Vorname, Geschlecht, Geburtsdatum, Strasse, PLZ, Ort, Land, Email, Telefon`

## Besonderheiten

Schüler-Stammdaten werden zunächst mit dem Status `2 = Neu` importiert, da zu diesem Zeitpunkt noch keine Zuweisung zu Klassen und Zeiträumen existiert.