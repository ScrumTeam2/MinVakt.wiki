# Prosjektstruktur
Dette dokumentet beskriver hvilke biblioteker og rammeverk vi bruker til prosjektet, i tillegg til fil- og katalogstruktur.

## Rammeverk
- JAX-RS (Jersey) for REST-API

## Biblioteker
- _TODO_

## Struktur
All ordinær Java-kode ligger i **src/main/java**-mappen i rotmappen til prosjektet, mens alt av testkode (Java) ligger i **src/test/java**-mappen. Hele backend-delen av prosjektet ligger i prosjektpakken **no.ntnu.stud.minvakt**. I denne pakken finnes følgende underpakker:
- Databasekommunikasjon: **src/main/java/no/ntnu/stud/minvakt/database**
- REST-kode: **src/main/java/no/ntnu/stud/minvakt/services**
- Dataklasser (f.eks. User): **src/main/java/no/ntnu/stud/minvakt/data**
- Backend-logikk: **src/main/java/no/ntnu/stud/minvakt/controller**
- Hjelpeklasser/verktøy: **src/main/java/no/ntnu/stud/minvakt/util**

Frontend-delen av prosjektet kan finnes i **src/main/webapp**, og har følgende struktur:
- JavaScript-kode: **src/main/webapp/js**
- HTML-kode: **src/main/webapp/html**
- CSS-kode: **src/main/webapp/css**