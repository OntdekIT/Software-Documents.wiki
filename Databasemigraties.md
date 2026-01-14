# Toevoeging Najaar 2025
**Ik ga hier de vernieuwde kijk naar database migraties neerzetten die wij in het Najaar van 2025 hebben gemaakt. Ik laat het werk van de vorige groepjes wel staan maar het kan dus zijn dat niet alles meer actueel is!**

## Migraties inladen in de database
Wanneer de applicatie voor de eerste keer runt wordt er in de database een migratie ingeladen die deze volledig voor jullie zal inrichten met de benodigde tabellen en gegevens. Dit opzetten gebeurt automatisch en hierdoor hebben jullie allemaal een eigen database draaien op jullie eigen laptop en kunnen jullie elkaar hier niet mee in de weg zitten als er bij iemand iets mis gaat.
![Database Diagram](https://github.com/OntdekIT/Software-Documents/blob/40cba53a2dc2cb6afcc55c525b1e780a1e43057d/s3nj25/Database%20Diagram.png)
Hier is een diagram voor hoe de database er nu uitziet.

## Advies voor nieuwe databases
Wij raden aan om samen met Will twee nieuwe databases op te zetten. De huidige database is ergens in de voorgaande semester ingericht en hij slaat eigenlijk nergens op.
Wij raden aan om 2 databases te gaan gebruiken. Eentje voor alle meet en regio data, en eentje met alle data van de users. Hierdoor maak je een seperation of concerns. 

## Nieuwe plan voor het ophalen van de meetgegevens
![Proces voorstel ophalen meetgegevens](https://github.com/OntdekIT/Software-Documents/blob/40cba53a2dc2cb6afcc55c525b1e780a1e43057d/s3nj25/OphalenMeetgegevensDiagram.png) 




# (**OUD**) Introductie

Om de data in een (toekomstige) productieomgeving te beschermen en om de structuur van de database tussen alle verschillende omgevingen gelijk te houden wordt er in de backend gewerkt met databasemigraties. Dit principe werkt met SQL scripts in oplopende versies waarin databasewijzigingen (zoals het toevoegen van een nieuwe tabel of het hernoemen van een kolom) weggezet worden. Ook wordt er in een databasetabel bijgehouden welke versie actueel is. Tijdens het starten van de applicatie wordt er gekeken wat de laatste versie is, en worden de laatst toegevoegde SQL scripts uitgevoerd om de database actueel te houden.

In dit project wordt er gebruikgemaakt van Flyway om databasemigraties te beheren. Hiervoor is gekozen omdat de tool open source is, goede integratie biedt met Spring Boot en omdat de gratis versie de mogelijkheid biedt om 'undo' migraties te maken.

# (**OUD**) Configuratie

## Database

Voor het uitvoeren van de initiële migratie is een lege database vereist. Ook is het mogelijk om een database dump van een database waarin migraties uitgevoerd zijn toe te passen.

Tijdens het uitvoeren van de databasemigraties wordt de `flyway_schema_history` tabel aangemaakt en/of bijgwerkt. In deze tabel wordt bijgehouden welke migratie scripts uitgevoerd zijn.

In de initiële databasemigratie worden er meerdere gebruikers aangemaakt, maar is er maar één gebruiker met een werkend wachtwoord. Dit is gebruiker `Arjan Gosens` met het wachtwoord `Qwerty123!`. Aangezien het authenticatiesysteem gebruikmaakt van multi-factor authenticatie is het noodzakelijk om het e-mailadres aan te passen naar een geldig e-mailadres zodat je je loginverzoek kan bevestigen.


## `flyway.conf` config file

Flyway maakt gebruik van de `flyway.conf` configuration file om verbinding te kunnen maken met de database. Dit bestand dient in de root directory van de backend te staan. De config file wordt door de .gitignore uit de repository gehouden, waardoor deze dus handmatig aangemaakt moet worden in een development omgeving. In de root directory staat `example.flyway.conf`, welke gekopiëerd kan worden om het `flyway.conf` bestand aan te maken. Hieronder is de content van `example.flyway.conf` te zien.

```text
flyway.url=jdbc:mariadb://localhostxxxxxx
flyway.user=gebruiker
flyway.password=wachtwoord
flyway.schemas=database
```


## `application.properties` config file

In `application.properties` staan instellingen voor Hibernate, het ORM dat in de backend gebruikt wordt. Het ORM is zodanig ingesteld dat deze de huidige databasestructuur valideert (door `spring.jpa.hibernate.ddl-auto=validate`). Op het moment dat de structuur van de domeinmodellen niet matcht met de databasestructuur crasht de applicatie. Mocht je deze functionaliteit uit kunnen zetten, dan kan deze setting op `none` gezet worden.

Enkel `validate` en `none` zijn veilige opties om aan deze setting toe te kennen. Andere opties kunnen de databasestructuur aanpassen en daardoor dus schade aanrichten!


# (**OUD**) Migratie scripts

Wijzigingen aan de databasestructuur dienen in migratie scripts gezet te worden zodat ze uitgevoerd kunnen worden. Alle bestaande scripts staan in `<project root>/src/main/resources/db/migration`. Nieuwe scripts moeten hier ook bijgezet worden zodat de tool ze kan vinden.

De bestandsnamen van migratie scripts moeten het volgende format volgen: `<versie>__<beschrijving>.sql` (bijvoorbeeld `V1_0_4__add_user_roles.sql`). Migraties worden in oplopende volgorde van versie uitgevoerd.

Hieronder is het script `V1_0_4__add_user_roles.sql` als voorbeeld weergegeven:

```sql
ALTER TABLE ontdekstation013.`user` CHANGE is_admin `role` TINYINT DEFAULT 0 NOT NULL;
ALTER TABLE ontdekstation013.`user` MODIFY COLUMN `role` TINYINT DEFAULT 0 NOT NULL;
```


# (**OUD**) Migraties uitvoeren

Migraties worden standaard uitgevoerd bij het starten van de backend API. Ook kun je ze handmatig uitvoeren met de Maven CLI.

Het commando `$ mvn clean flyway:migrate` kan uitgevoerd worden om migraties uit te voeren.

Het commando `$ mvn flyway:info` kan uitgevoerd worden om te controleren welke migraties uitgevoerd zijn.


# (**OUD**) Best practices

* Maak voordat je een nieuwe migratie maakt en uitvoert een database dump, zodat je hiernaartoe terug kan restoren op het moment dat je migratie script fouten bevat.
* Voer gemaakte databasemigraties eerst lokaal uit voordat je ze toepast in een productieomgeving.
* Geef migratie scripts een duidelijke naam, zodat je weet welke wijzigingen in welk script toegepast zijn.


# (**OUD**) Hulpmiddelen en bronnen

* https://www.baeldung.com/database-migrations-with-flyway