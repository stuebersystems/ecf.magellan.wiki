Ecf               | MAGELLAN
----------------- | --------
`StudentSubjects` | SchuelerFachdaten

## Zuordnung der Felder

Ecf                     | Typ     | MAGELLAN           | Beschreibung
----------------------- | ------- | ------------------ | ------------
Id                      | text    | -                  | -        
SchoolTermId            | text*   | Zeitraum           | Verweis auf `Zeitraeume` (Berechnet)
SchoolClassId           | text*   | Klasse             | Verweis auf `Klassen` (GUIDExtern)
StudentId               | text*   | Schueler           | Verweis auf `Schueler` (GUIDExtern) 
\-                      | number* | SchuelerZeitraumID | Berechnet sich aus `Zeitraum, Klasse, Schueler`
SubjectId               | text*   | Fach               | Verweis auf `Faecher` (Kuerzel) 
CourseNo                | text    | Kursnummer         | -
CourseTypeId            | text    | Unterrichtsart     | Verweis auf `Unterrichtsarten` (Kuerzel)
TeacherId               | text    | Lehrer             | Verweis auf `tblLehrer` (GUIDExtern)
Grade1ValueId           | text    | Endnote1           | Verweis auf `Noten` (Notenkuerzel)
Grade1AchievementTypeId | text    | Leistungsart       | Verweis auf `Leistungsarten` (Kuerzel)
Passfail                | text    | Bestanden          | -

## Erkennung und Unterscheidung

Anhand der Werte `Zeitraum`, `Klasse`, `Schueler` wird in MAGELLAN 
die `SchuelerZeitraumID` (Verweis auf Schueler-Laufbahn) ermittelt.

Ein Datensatz in `SchuelerFachdaten` wird anhand der Werte `SchuelerZeitraumID`, `Fach`, `Unterrichtsart`, `Kursnummer` erkannt. 
Ist ein Eintrag in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Lehrer, Endnote1, Leistungsart, Bestanden`
