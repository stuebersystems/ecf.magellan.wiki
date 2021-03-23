Ecf                      | MAGELLAN
------------------------ | --------
`StudenForeignLanguages` | Schueler

## Zuordnung der Felder

<table>
    <thead>
        <tr>
            <th>Ecf</th>
            <th>Typ</th>
            <th>MAGELLAN</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>StudentId</td>
            <td>text</td>
            <td>GUIDExtern</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan="4">LanguageId</td>
            <td rowspan="4">text</td>
            <td>Fremdsprache1</td>
            <td rowspan="4">Verweist auf Faecher</td>
        </tr>
        <tr>
            <td>Fremdsprache2</td>
        </tr>
        <tr>
            <td>Fremdsprache3</td>
        </tr>
        <tr>
            <td>Fremdsprache4</td>
        </tr>
        <tr>
            <td>SequenceNo</td>
            <td >number</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan="4">FromLevel</td>
            <td rowspan="4">number</td>
            <td>Fremdsprache1Von</td>
            <td rowspan="4">-</td>
        </tr>
        <tr>
            <td>Fremdsprache2Von</td>
        </tr>
        <tr>
            <td>Fremdsprache3Von</td>
        </tr>
        <tr>
            <td>Fremdsprache4Von</td>
        </tr>
        <tr>
            <td rowspan="4">ToLevel</td>
            <td rowspan="4">number</td>
            <td>Fremdsprache1Bis</td>
            <td rowspan="4">-</td>
        </tr>
        <tr>
            <td>Fremdsprache2Bis</td>
        </tr>
        <tr>
            <td>Fremdsprache3Bis</td>
        </tr>
        <tr>
            <td>Fremdsprache4Bis</td>
        </tr>
    </tbody>
</table>

## Erkennung und Unterscheidung

Ein Schüler-Datensatz wird anhand des Wertes `GUIDExtern` erkannt. 
Ein Faecher-Datensatz wird anhand des Wertes `FremdspracheX` erkannt (X steht für die jeweilige Fremdsprache 1-4)
Sind beide Werte in MAGELLAN vorhanden wird aktualisiert, ansonsten erhalten Sie eine Meldung.

## Felder für die Aktualisierung

* `Fremdsprache1, Fremdsprache1Von, Fremdpsprache1Bis`
* `Fremdsprache2, Fremdsprache2Von, Fremdpsprache2Bis`
* `Fremdsprache3, Fremdsprache3Von, Fremdpsprache3Bis`
* `Fremdsprache4, Fremdsprache4Von, Fremdpsprache4Bis`

## Besonderheiten

Es werden keine Datensätze hinzugefügt, lediglich der Schüler-Datensatz um die Fremsprachen-Informationen erweitert.
