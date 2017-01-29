# Servertjenester
I dette dokumentet er alle REST-ressursene beskrevet. REST-endpointene kunne ha vært mer RESTful ved å gjøre om en del POST-kall til PUT- og DELETE-kall.

|Service| URI | Metoder |Beskrivelse| Parametre|return|
|-------|-----|--------|----------|-----|---|
|Availability| /availability/user | GET |Henter tilgjengelige datoer for bruker|---|--|
|Availability| /availability/setAvailable | POST |Setter tilgjengelige datoer(shifts) for en bruker|String list|--|
|| /availability/user | GET: list alle tilgjengelige vakter for egen bruker |--|--|@return  if not admin: Response UNAUTHORIZED
     *          if not successful: Response BAD_REQUEST
     *          if successful: Response OK|
|| /shift |POST  |--|--|--|
||  /shift|GET |--|--|--|