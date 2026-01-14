# Introductie

Om je op weg te helpen met het opzetten van het project staan hier de stappen beschreven die je moet volgen.


## Inhoudsopgave

1. Over het project
1. Vereisten software
1. Clone backend en frontend
1. Installatie database
1. Dependencies configureren


## Over het project

Ontdekstation organiseert samen met Bibliotheek Midden-Brabant workshops voor jong en oud die hun talenten kunnen ontdekken op het gebied van wetenschap en techniek. Er is een project opgezet om de temperatuur en luchtkwaliteit te meten. Er worden workshops gegeven voor het maken van een meetstation. Een meetstation verzamelt data en verstuurt die naar 'Meet je Stad'. Deze web applicatie haalt de data weer op van de API van Meet je Stad. De gegevens worden overzichtelijk weergegeven op de home pagina van de MB-Ontdekt applicatie.


### Vereisten software

1. **Git:** Download een Git client (bijvoorbeeld GitKraken, Github Desktop)
1. **Java JDK:** Download [Java JDK 21](https://www.oracle.com/java/technologies/downloads/#java21?er=221886)
1. **Node.js:** Download [Node.js](https://nodejs.org/en)
1. **Docker:** Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)
1. **Intelij IDEA:** Download [Intelij IDEA](https://www.jetbrains.com/idea/) Dit is de aangeraden IDE voor dit project je kunt gratis een licentie verkrijgen via het [studentplein](https://portal.fontysict.nl/Studentenplein/Shared%20Documents/JetBrainsResharperUltimate.pdf)


### Clone backend en frontend

**Met terminal**
1. **Backend** 
``` 
git clone https://github.com/OntdekIT/Software-BackEnd.git
cd Software-Backend
```
2. **Frontend** 
```
git clone https://github.com/OntdekIT/Software-FrontEnd.git
cd Software-Frontend
```

**Met git-client**

Je kunt ook de link kopiëren en in de git-client de optie 'clone repository' kiezen

![afbeelding](https://github.com/user-attachments/assets/f7e5c0f9-a224-4d08-9ab8-4352b6cfcf93)


### Database installatie

De database wordt automatisch geïlleeerd zodra je de applicatie draait in docker. 


### Dependencies configureren

Backend: `mvn clean install`

Frontend: `npm install`


### Backend configuratie

Voordat de backend kan draaien moeten er een aantal dingen geconfigureerd worden:


#### .env

Locatie: `<root directory>\ClimateChecker\src\main\resources\.env.example`

In het `.env` bestand dienen de databaseconfiguratie en SMTP server configratie te staan. Het daadwerkelijke bestand is opgenomen in de `.gitignore` om gevoelige gegevens niet bloot te stellen, dus deze zal bij het clonen van het project ontbreken.

In dezelfde directory staat echter wel een `.env.example` bestand. Dit bestand kan als basis voor het `.env` bestand dienen door deze te kopiëren en te hernoemen. Bij een overdracht zal de daadwerkelijke content doorgegeven worden. Je zult in dit project twee `.env` bestanden moeten maken. 1 Voor een development omgeving genaamd `.env.development` en 1 voor de productieomgeving `.env.production`. Je moet in je run configuration een envirronment variable file aangeven, zorg dat je de juiste .env aan de juiste run config koppelt. Development voor de run in debug en production voor de docker compose. 

BELANGRIJK SPRING_DATASOURCE_USERNAME=root. Een andere gebruikersnaam werkt in dit geval niet.

#### flyway.conf (optioneel)

Locatie: `<root directory>\ClimateChecker\flyway.conf`

Om [databasemigraties](https://github.com/OntdekIT/Software-Documents/wiki/Databasemigraties) op de commandline uit te kunnen voeren is het `flyway.conf` bestand vereist. In dezelfde directory staat het `example.flyway.conf` bestand dat als basis hiervoor kan dienen. Let hierbij op dat de gegevens in dit bestand moeten matchen met de databaseconfiguratie!