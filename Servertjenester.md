# Servertjenester
I dette dokumentet er alle REST-ressursene beskrevet. REST-endpointene kunne ha vært mer RESTful ved å gjøre om en del POST-kall til PUT- og DELETE-kall. Parametre og return er med i javadoc.

|Service| URI | Metode |Beskrivelse|
|-------|-----|--------|----------|
|Availability| /availability/user | GET |Returnerer alle tilgjengelige vakter for egen bruker|
|Availability| /availability/setAvailable | POST |Setter tilgjengelige datoer(shifts) for en bruker|
|Availability| /availability/date | GET |Returnerer vakter for en bruker gitt dato|
|Availability| /availability/deleteAvailable | POST |Setter valgte datoer for tilgjengelighet som ikke tilgjengelig |
|Availability| /availability/shift/{shiftid} | GET | Returnerer tilgjengelige brukere for en shift  |

|| /shift |POST  |--|
||  /shift|GET |--|--|