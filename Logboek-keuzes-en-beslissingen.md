# Inleiding

In een langlopend project waar verschillende groepen aan werken, worden er veel aanpassingen gemaakt die niet bij iedereen op één lijn staan. In de periode van 2024 najaar is een groot deel van de code aangepast om het lees- en onderhoudbaar te maken. Hieronder wordt beschreven waarom er bepaalde keuzes zijn gemaakt bij het aanpassen van de code. Om het op deze manier bij te houden wordt er voorkomen dat bij volgende projectgroepen dezelfde vragen of problemen ontstaan.

## Inhoud
Bij zowel de code als de informatie met betrekking tot de overdracht zijn er keuzes gemaakt om het makkelijker te maken voor volgende groepen. Denk hierbij aan de volgende onderwerpen:
* Architectuur
* Inhoud van methodes
* Naamgeving
* Documentatie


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

// Voorbeeld van grote methodes en kleine methodes

#### Naamgeving
Als aanvulling op de inhoud van methodes is een duidelijke naamgeving van belang. Check hiervoor deze wiki over de [code conventies](https://github.com/OntdekIT/Software-Documents/wiki/Code-conventies).

#### Documentatie
Om de overdracht voor iedereen duidelijk en consistent te houden is er in deze repository een centrale plek voor documentatie aangemaakt. De reden hiervoor is dat iedere projectgroep een eigen SCRUM bord heeft gemaakt.