# Introductie

Om als projectgroep goed samen te kunnen werken is het belangrijk om afspraken met elkaar te maken. Op deze pagina wordt uitgelegd welke afspraken wij (team nj24) als projectgroep gemaakt hebben en lichten wij onze workflow toe.


# Workflow

Sinds sprint 5 van nj24 wordt de voortgang van het project in [GitHub projects](https://github.com/orgs/OntdekIT/projects/12) bijgehouden. De voornaamste reden voor deze switch is om overdrachten makkelijker te maken, aangezien een nieuw team de product backlog over kan nemen. Een ander voordeel is het feit dat alles (source code, documentatie en de voortgang van het project) bij elkaar in GitHub staat.


## Backlog

De product backlog en sprint backlogs worden in het `Backlog` overzicht weergegeven. Een screenshot van dit overzicht is hieronder te zien. In de [settings](https://github.com/orgs/OntdekIT/projects/12/settings/fields/154185875) voor het project is het mogelijk om nieuwe iteraties aan te maken, welke vervolgens in dit overzicht weergegeven worden. De issues die in `No iteration` staan vormen de product backlog.

![Backlog overzicht](https://github.com/user-attachments/assets/140fb0ee-c2e5-461a-92bb-3e67e56fd8e9)


## Huidige iteratie

Een scrum bord van de huidige iteratie is te vinden in het `Current iteration`overzicht (zie screenshot hieronder). Dit overzicht wordt gebruikt om de voortgang van taken en user stories (beiden gezien als issues in GitHub projects) binnen de huidige sprint bij te houden. De issues die aan een sprint gekoppeld zijn verschijnen automatisch na de startdatum van de sprint.

![Current iteration overzicht](https://github.com/user-attachments/assets/3dbe2a9a-cc61-4f38-b18d-8ccdfd68b97a)


## Issues

Alle taken en user stories binnen dit project worden als issues in GitHub gezet, dit is noodzakelijk doordat GitHub Projects met issues werkt. In het onderstaande screenshot is een voorbeeld van een issue te zien.

![Issue](https://github.com/user-attachments/assets/9c74afb4-bb0e-4bda-9c59-e2bb24680a03)


## Naam en beschrijving

Bij user stories is het handig om de user story zelf als naam van de issue te gebruiken. De acceptatiecriteria kunnen dan in de beschrijving toegevoegd worden zodat je deze makkelijk kan bekijken.


### Start- en einddatum

Om later een burndown chart te kunnen genereren is het handig om aan te geven wanneer je aan een issue begint en wanneer je er klaar mee bent. Dit kan met de `Started on` en `Completed on` velden. Helaas worden deze velden niet automatisch bijgewerkt, en dien je deze dus aan te passen wanneer je een issue naar `In progress` en `Done` verplaatst.


### Status

Het `Status` veld geeft de voortgang van een bepaalde issue aan. De volgende waardes kunnen hieraan toegekend worden:

| Status | Beschrijving |
|---|---|
| Todo | Hieraan is nog niet begonnen |
| Blocked | Er kan niet aan dit issue gewerkt worden (doordat deze bijvoorbeeld afhankelijk is van een ander issue of stakeholder feedback) (tip: licht de reden ook toe in de beschrijving) |
| In Progress | Er wordt actief aan dit issue gewerkt |
| Review | Het issue kan door een ander groepslid gecontroleerd worden (a.d.h.v. de definition of done) |
| Done | Het issue is afgerond |


### Prioriteiten

De prioriteit van een issue geeft aan hoe belangrijk deze is voor de stakeholders en/of de werking van het project. De prioriteiten van issues dienen samen met de stakeholders opgesteld te worden.

1. `Critical` (hoogste prioriteit)
2. `High`
3. `Medium`
4. `Low` (laagste prioriteit)


### Story points

Om sprints goed in te kunnen plannen wordt er gebruikgemaakt van story points. Hierbij zijn de richtlijnen aangehouden dat 1 story point als een halve dag telt. Stel dat je 2 dagen met een issue bezig denkt te zijn, dan worden hier dus 4 story points aan toegekend.


### Van draft naar issue

Op het moment dat een issue in de backlog aangemaakt wordt is dit een draft. In principe is er niks mis met een draft, maar biedt het minder functionaliteiten dan een volwaardig issue. Het is bijvoorbeeld pas mogelijk om labels toe te kennen op het moment dat het een echte issue is.

Door op `Convert to issue` te drukken kan de draft naar een volwaardig issue omgezet worden. Een groot nadeel van issues is het feit dat deze altijd aan één repository gekoppeld moeten worden, terwijl veel user stories vaak op meerdere repositories raakvlakken hebben. Om die reden is ervoor gekozen om alle issues aan de `Software-Documents` repository te koppelen, zodat alles op één plek staat.


# Definition of done

De definition of done bepaalt wanneer een bepaald onderdeel en/of gemaakte documentatie af is. Pas als aan de criteria hierin voldaan wordt kan de bijbehorende issue of user story naar `Done` verplaatst worden.


## Documentatie 

* De documentatie wordt na afloop nagekeken door ons, de projectgroep. Het is ook belangrijk dat de groepsdocent het controleert en feedback geeft.  
* Als de feedback is verwerkt en de wijzigingen goed zijn dan is het af.
* De kwaliteitsmanager controleert aan het eind van de sprint of de documentatie compleet is. Er wordt gecontroleerd op: 
  * Taalfouten en zinsopbouw 
  * Inhoud 
  * Structuur 


## Software 

Voor de software zijn er een aantal regels die we aanhouden voor het beslissen wanneer het werk af is. 
* Op het moment dat de feature voldoet aan de acceptatiecriteria kan het worden getest 
* De testen worden volgens de testcases aangepakt 
* Als de testen succesvol zijn kan de feature gemerged worden 
* Er wordt een merge request gestuurd. Die wordt bekeken door de git-master 
* Om eerder conflicten op te lossen, merge je de develop branch in je feature branch 
* Na het succesvol mergen, kan de feature branch verwijderd worden 
* Na het testen en mergen is de feature afgerond 


# Best practices

* Probeer grote user stories en/of taken op te splitsen in meerdere kleine issues zodat ze makkelijker te plannen zijn.
* Voeg de acceptatiecriteria toe aan de beschrijving van een issue, zodat deze makkelijk terug te vinden zijn.
* Wacht niet te lang met documenteren, aangezien dit makkelijker gaat als je uitgevoerde taken nog recent zijn.


# Hulpmiddelen en bronnen
* [Team planning](https://github.com/orgs/OntdekIT/projects/12)
* [GitHub Projects documentatie](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)