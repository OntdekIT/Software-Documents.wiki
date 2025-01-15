# Inleiding

In een langlopend project waar verschillende groepen aan werken, worden er veel aanpassingen gemaakt die niet bij iedereen op één lijn staan. In de periode van 2024 najaar is een groot deel van de code aangepast om het lees- en onderhoudbaar te maken. Hieronder wordt beschreven waarom er bepaalde keuzes zijn gemaakt bij het aanpassen van de code. Om het op deze manier bij te houden wordt er voorkomen dat bij volgende projectgroepen dezelfde vragen of problemen ontstaan.

## Inhoud
Bij zowel de code als de informatie met betrekking tot de overdracht zijn er keuzes gemaakt om het makkelijker te maken voor volgende groepen. Denk hierbij aan de volgende onderwerpen:
* Architectuur
* Inhoud van methodes
* Naamgeving
* Documentatie
* Databasemigratie
* Centraal SCRUM bord


#### Architectuur
In eerste instantie had de backend architectuur een variant van de 'clean architecture' ontwikkeld. Dit werd omgebouwd naar een variant van de 'vertical slice architecture'. Uiteindelijk zijn dat termen die een bepaalde architectuur beschrijft. Het probleem was dat er meerdere structuren door elkaar heen liepen en er geen consistentie was. Daarom is het project als volgt gestructureerd:
```
climateChecker/
  /config
    Config1.java
  /exceptions
    Exception1.java
  /features
    /feature1
    /feature2
    /feature3
      /feature 3.1
  /utility
```
De reden van deze beslissing is om een feature zoveel mogelijk onafhankelijk te maken van andere features. De inhoud die bij een feature hoort blijft bij de feature.

#### Inhoud van methodes
Om het makkelijker te maken voor iedere ontwikkelaar proberen we methodes klein te houden. Het gebeurt wel eens dat er veel handelingen zijn in een bedrijfsproces. Splits in dat geval de methodes op in kleinere methodes. In vorige versies was dat niet het geval. Grote, onleesbare methodes maken het moeilijk te onderhouden.

#### Naamgeving
Als aanvulling op de inhoud van methodes is een duidelijke naamgeving van belang. Check hiervoor deze wiki over de [code conventies](https://github.com/OntdekIT/Software-Documents/wiki/Code-conventies).

#### Documentatie
Om de overdracht voor iedereen duidelijk en consistent te houden is er in deze repository één centrale plek voor documentatie aangemaakt. De wiki in deze repository dient als centrale plek waar documentatie gepost kan worden. Er wordt verwacht dat er vanaf `S3vj25` documentatie voortaan in de wiki wordt gezet. Dit betreft analyse- en ontwerpdocumenten, klassendiagrammen, notulen etc.

#### Databasemigratie
`S3nj24` heeft samen in overleg met de stakeholders een databasemigratie tool geïntroduceerd. Voor meer informatie, check deze pagina over [Flyway Databasemigrations](https://github.com/OntdekIT/Software-Documents/wiki/Databasemigraties). In dit project wordt er gebruikgemaakt van Flyway om databasemigraties te beheren. Hiervoor is gekozen omdat de tool open source is, goede integratie biedt met Spring Boot en omdat de gratis versie de mogelijkheid biedt om 'undo' migraties te maken.

#### Centraal SCRUM bord
Om een overzicht te hebben van de uitgevoerde taken in een projectgroep is er gekozen om een centraal SCRUM bord op te zetten binnen de Github omgeving. Hier is voor gekozen zodat het consistent en duidelijk is. Taken die niet afgerond zijn, kunnen makkelijk doorgezet worden naar volgende projectgroepen. Meer informatie lees je over [projectmanagement](https://github.com/OntdekIT/Software-Documents/wiki/Projectmanagement) van het project.

#### Taken s3nj24
Het plan was om nieuwe functionaliteit te implementeren. Dit gaat over:
* Administratieve gedeelte
* Notificaties

Uiteindelijk is er in overleg besloten om niet te focussen op nieuwe functionaliteit, maar op het verbeteren van de huidige code. Er zijn 2 features gerefactored: users ( + authenticatie) en workshops. De volgende features die nodig bijgewerkt moeten worden in de backend en prioriteit hebben zijn:
* Station
* Neighbourhood
* Meetjestad (Externe API)
* Measurement

Daarnaast is er afgesproken om te focussen op integratie- en E2E testen die geautomatiseerd zijn in de CI/CD om het ontwikkelproces en de code te verbeteren op kwaliteit.