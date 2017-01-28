# Sikkerhet
Vi har forholdt oss til sikkerhetsanbefalingene til OWASP, mer nøyaktig deres topp 10-liste over sikkerhetsrisikoer.

## A1 - Injection
__Vårt system kjører spørringer opp mot en MySQL-tjener, og vi kan da være eksponert for A1.__
- Det er kun DBManager-klassene i backend-koden vår som har direkte tilgang til databasen
- Vi har sørget for at alle spørringer mot databasen blir kjørt gjennom prepared statements (PreparedStatement), der all inndata er pakket inn i parametre. Ved dette sikrer vi oss mot alt av forutsigbare SQL-injeksjoner. Vårt system kjører ingen andre typer kommandoer som kan eksponeres for slike injeksjoner.

## A2 - Broken Authentication and Session Management
__Vårt system inkluderer brukerinnlogging og sesjoner, og vi kan da være eksponert for A2.__
- Våre passord oppfyller kravet definert i visjonsdokumentet (Dette blir validert både client-side og server-side)
- Passordene blir hashet sammen med en salt, og kun hash og salt lagres i database
- Vi bruker Java EEs innebygde sesjonshåndtering, dvs. det lages en JSESSIONID-cookie som ikke kan aksesseres fra JavaScript (HttpOnly)
- Sesjoner har utløpstid, både client-side (sessionStorage) og server-side
- Når en bruker logges ut, slettes sesjonstokenen

## A3 - Cross-Site Scripting (XSS)
__Vårt system tar inn inndata fra brukere, og vi kan da være eksponert for A3.__
- Servleten er stilt inn til å legge til HTTP-headere som instruerer nettlesere til å filtrere XSS-forsøk ([OWASP-headere](https://www.owasp.org/index.php/OWASP_Secure_Headers_Project#tab=Headers))
- Alle strenger som sendes til REST-endpointene blir filtrert for HTML

## A4 - Insecure Direct Object References
__Vårt system har REST-endpointer som inneholder reelle navn/nøkler, og vi kan da være eksponert for A4.__
- Alle REST-endpoints sjekker om klienten har tilstrekkelig autorisasjon for å få tilgang til ressursen. En bruker vil derfor ikke kunne manipulere URL for å få tilgang til ressursen ment for andre
- Hvis en bruker skal aksessere noe som har direkte tilkobling til en selv, bestemmes dette av sesjonen, og ikke inndata. Et eksempel er REST-kallet for å få egne vakter: Det er ~~/shift~~, og ikke ~~/shift/{minId}~~