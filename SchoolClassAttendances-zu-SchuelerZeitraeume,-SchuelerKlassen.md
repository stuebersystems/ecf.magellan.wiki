Ecf                      | MAGELLAN
------------------------ | --------
`SchoolClassAttendances` | SchuelerZeitraeume
`SchoolClassAttendances` | SchuelerKlassen

## Erklärung

Hier handelt es sich um die Schüler-Laufbahn, der Werdegang des Schülers innerhalb der Schule.

## Zuordnung der Felder

Ecf           | Typ   | MAGELLAN
------------- | ----- | --------
Id            | text  | -
SchoolTermId  | text* | Verweis auf `Zeitraeume` (Berechnet)
SchoolClassId | text* | Verweis auf `Klassen` (GUIDExtern)
StudentId     | text* | Verweis auf `Schueler` (GUIDExtern)
Status        | text  | Laufbahnbesonderheit (z.b Wiederholer)

## Erkennung und Unterscheidung

Ein Datensatz wird anhand der Werte `SchoolTermId`, `SchoolClassId`, `StudentId` erkannt.
Zuerst werden die passenden IDs in MAGELLAN zusammengesucht und dann die Kombination in der Tabelle `SchuelerZeitraeume`.
Ist der Datensatz in MAGELLAN vorhanden wird der Datensatz **nicht berücksichtigt**, ansonsten hinzugefügt.

## Felder für die Aktualisierung

Schüler-Laufbahnen werden nicht aktualisiert.

## Besonderheiten

Wird eine Schüler-Laubahn hinzugefügt wird die Tabelle `Schueler` aktualisiert.
Das Feld `Status` wird auf 3 (Eingeschulter Schüler) gesetzt.
