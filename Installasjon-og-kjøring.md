# Installasjon
Det er forutsatt at følgende allerede er satt opp/installert:
- MySQL-server
- Java 8
- Tomcat 7 eller nyere

1. Last ned/clone prosjektet fra GitHub
2. Lag en ny database, og importer databaseskjemaet fra `sql/db.sql`
3. Gå til `src/main/webapp/WEB-INF/MinVakt.properties`, endre innloggingsdetaljer for MySQL og mail
4. For å bygge prosjektet, kjør `mvn compile`

# Kjøring
For øyeblikket kan prosjektet kun kjøres gjennom IntelliJ Idea Ultimate. Idéelt sett ville dette kunne gjøres direkte med `mvn tomcat7:run`, men vi har ikke fått dette til å fungere.

1. Fra menyen, gå til Run -> Edit configurations
2. Trykk på +-tegnet øverst til høyre, og velg Tomcat server -> Local
3. Trykk på Fix-knappen, og velg MinVakt-war exploded
4. Trykk OK, og kjør den nye konfigurasjonen

# Brukere
Assistentbruker - 
Brukernavn: email2@minvaktscrum.no
Passord: password

Adminbruker - 
Brukernavn: admin
Passord: password
