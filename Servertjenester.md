# Servertjenester
I dette dokumentet er alle REST-ressursene beskrevet. REST-endpointene kunne ha vært mer RESTful ved å gjøre om en del POST-kall til PUT- og DELETE-kall. Parametre og return er med i javadoc.

|Service| URI | Metoder |Beskrivelse|
|-------|-----|--------|----------|
|Availability| /availability/user | GET |Returnerer tilgjengelige datoer for bruker|
|Availability| /availability/setAvailable | POST |Setter tilgjengelige datoer(shifts) for en bruker|
|Availability| /availability/date | GET |Returnerer vakter for en bruker gitt dato|
|            | /availability/user | GET: list alle tilgjengelige vakter for egen bruker |
|| /shift |POST  |--|
||  /shift|GET |--|--|