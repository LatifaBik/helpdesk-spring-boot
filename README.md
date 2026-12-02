# Helpdesk

En Spring Boot-applikation för att skapa och hantera supportärenden.

## Förutsättningar

- JDK 27, enligt `pom.xml`, och IntelliJ IDEA.
- Docker med Docker Compose.
- Portarna 3307 och 8081 lediga på datorn.

## Starta med en tom databas

1. Klona projektet och öppna det som ett Maven-projekt i IntelliJ. Välj JDK 27 som Project SDK.
2. Starta Docker och kör följande i projektets rotkatalog:

   ```sh
   docker compose up -d
   ```

   Compose startar MySQL 8.4 och skapar databasen `helpdesk` samt användaren `helpdesk`. Vänta tills MySQL är redo innan applikationen startas. Databasen sparas i en Docker-volym och är därför inte tom vid efterföljande starter.
3. Skapa eller redigera en Spring Boot-run-konfiguration i IntelliJ för `HelpdeskSpringBootApplication`. Ange `local` under **Active profiles** och följande under **Environment variables**:

   ```text
   DB_USERNAME=helpdesk
   DB_PASSWORD=helpdesk-local
   SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3307/helpdesk
   HELPDESK_TEST_PASSWORD=test
   HELPDESK_AGENT_PASSWORD=agent
   ```

   `SPRING_DATASOURCE_URL` behövs eftersom `application.properties` använder port 3306, medan Compose publicerar MySQL på datorns port 3307. Databasuppgifterna ovan motsvarar `compose.yaml`.
4. Starta run-konfigurationen i IntelliJ. Hibernate skapar eller uppdaterar tabellerna automatiskt. Öppna sedan [inloggningssidan](http://localhost:8081/login).

## Lokala demokonton

Med profilen `local` skapas kontona första gången de saknas i databasen, förutsatt att respektive lösenordsvariabel är angiven och inte tom före start:

| Roll | Användarnamn | Lösenord med inställningarna ovan |
| --- | --- | --- |
| USER | `helpdesk-test-user` | `test` |
| AGENT | `helpdesk-test-agent` | `agent` |

Koden läser `HELPDESK_TEST_PASSWORD` för USER, **inte** `HELPDESK_USER_PASSWORD`. Befintliga kontons lösenord ändras inte om miljövariablerna ändras senare. Uppgifterna ovan är endast avsedda för lokal utveckling.

## Prova ärendeflödet

1. Logga in som `helpdesk-test-user` med `test`. Fyll i titel och beskrivning och välj **Skapa ärende**.
2. Logga ut och logga in som `helpdesk-test-agent` med `agent`. Öppna ärendet i listan.
3. Välj **Tilldela mig**, ändra status och välj **Spara status**. Skriv sedan en kommentar och välj **Skicka kommentar**.