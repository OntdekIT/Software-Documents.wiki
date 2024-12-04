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
Volg de stappen op deze [pagina](https://github.com/OntdekIT/Software-Documents/wiki/Database-installatie)

### Dependencies configureren
Typ het commando `mvn clean install` voor de backend
Typ het commando `npm install` voor de frontend