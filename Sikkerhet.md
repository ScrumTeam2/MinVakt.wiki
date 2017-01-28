# Sikkerhet
Vi har forholdt oss til sikkerhetsanbefalingene til OWASP, mer nøyaktig deres topp 10-liste over sikkerhetsrisikoer.

## A1 - Injection
Vårt system kjører spørringer opp mot en MySQL-tjener, og vi kan da potensielt være eksponert for A1.
Det er kun DBManager-klassene i backend-koden vår som har direkte tilgang til databasen. Vi har sørget for at alle spørringer mot databasen blir kjørt gjennom prepared statements (PreparedStatement), der all inndata er pakket inn i parametre. Ved dette sikrer vi oss mot alt av forutsigbare SQL-injeksjoner. Vårt system kjører ingen andre typer kommandoer som kan eksponeres for slike injeksjoner.

## A2 - Broken Authentication and Session Management
Vårt system inkluderer brukerinnlogging og sesjoner, og vi kan da potensielt være eksponert for A2.