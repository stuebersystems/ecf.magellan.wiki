Ecf                 | MAGELLAN
------------------- | --------
`StudentCustodians` | SchuelerSorgebe

## Zuordnung der Felder

Ecf              | Typ    | MAGELLAN    | Info
---------------- | ------ | ----------- | ----
StudentId        | text*  | GUIDExtern  | Verweist auf `Schueler`
CustodianId      | text*  | GUIDExtern  | Verweist auf `Sorgeberechtigte`
RelationshipType | text   | Verhaeltnis |

## Erkennung und Unterscheidung

Ein Datensatz wird anhand der Werte `StudentId` und `CustodianId` in den entsprechenden Tabellen erkannt. 
Sind beide Werte in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

## Felder für die Aktualisierung

`Verhaeltnis`

## Besonderheiten

`StudentId` und `CustodianId` sind jeweils die GUIDExtern der Tabellen `Schueler` und `Sorgeberechtigte`. 
Es wird zuerst überbrprüft, ob beide Werte in MAGELLAN vorhanden sind. Wenn nicht erhalten Sie eine entsprechende 
Meldung und der Datensatz wird übersprungen.