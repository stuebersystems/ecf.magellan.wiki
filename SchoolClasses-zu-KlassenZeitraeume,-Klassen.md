<table>
    <thead>
        <tr>
            <th>Ecf</th>
            <th>MAGELLAN</th>            
        </tr>
    </thead>
    <tbody>
        <tr>            
            <td rowspan=3><code>SchoolClasses</code></td>
        </tr>
        <tr>
            <td>Klassen</td>
        </tr>
        <tr>            
            <td>KlassenZeitraeume</td>
        </tr>        
    </tbody>
</table>

## Zuordnung der Felder zu Klassen

Ecf               | Typ     | MAGELLAN
----------------- | ------- | --------
FederationId      | text*   | GUIDExtern
Code              | text*   | Kürzel
Name              | text    | Langname1
SchoolClassTypeId | number* | Klassenart
GradeSystemId     | number* | Notenart

## Zuordnung der Felder zu KlassenZeitraeume

Ecf          | Typ     | MAGELLAN
------------ | ------- | --------
Id           | text*   | GUIDExtern

## Erkennung und Unterscheidung

### Klassen, KlassenZeitraeume

Ein Klassen Datensatz wird anhand des Wertes `FederationId` erkannt. 
Ist dieser Wert in MAGELLAN vorhanden wird aktualisiert, ansonsten hinzugefügt.

Ein KlassenZeitraum Datensatz wird anhand des Wertes `Id` erkannt.
Ist dieser Wert nicht in MAGELLAN vorhanden wird hinzugefügt.

## Felder für die Aktualisierung

### Klassen

`Bezeichnung, Klassenart, Notenart`

### KlassenZeitraeume

Werden nicht aktualisiert, da sie auf den Informationen der Klasse basieren und abbilden in welchem Zeitraum (Schulhalbjahr) sich die Klasse befindet.
