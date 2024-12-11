# Frontend

## Gebruikte technologieën

* Vite 5
* React v18
* Sass
* Bootstrap v5.3
* React Router
* React Bootstrap
* React Leaflet
* React Hook Form
* Recharts


## Structuur
### Bestandsindeling
* Assets
  * Hier staan bestanden voor de lettertype
* Components
  * Deze map bevat herbruikbare React-componenten.
    * Voorbeelden: knoppen, formulieren, navigatiemenu's.
* Context
  * De context/ map bevat bestanden die gebruik maken van de React Context API. Deze bestanden zorgen voor het beheren van globale state of functionaliteiten die door de hele applicatie nodig zijn.
* Domain
  * Domain bevat een bestand user-role.jsx, Dit bestand definieert een object met verschillende gebruikersrollen die in de applicatie worden gebruikt.
* Hooks
  * De hooks/ map bevat aangepaste React-hooks die logica encapsuleren en herbruikbaar maken in de applicatie. In dit geval bevat het bestand een hook genaamd useAuth, die helpt om eenvoudig toegang te krijgen tot de authenticatiecontext.
* Loaders
  * De loaders/ map bevat bestanden die specifieke gegevens of logica laden voordat bepaalde componenten of routes worden weergegeven. Deze bestanden worden vaak gebruikt om ervoor te zorgen dat benodigde data beschikbaar is voordat een pagina wordt gerenderd.
* Pages
  * De pages/ map bevat alle belangrijke pagina’s van de applicatie, georganiseerd in submappen en individuele bestanden. Dit maakt het eenvoudig om routes en functionaliteiten te structureren en overzichtelijk te houden.
* Utils
  * De utils/ map bevat helperfuncties en utility-logica die in de applicatie worden gebruikt. Deze bestanden zijn bedoeld om herbruikbare code te centraliseren, zodat duplicatie wordt voorkomen en de leesbaarheid van de code verbeterd wordt.
backend-api.jsx : Het bestand backend-api.jsx configureert een herbruikbare Axios-instantie om API-aanroepen naar de backend te vereenvoudigen.

## Routing
* De routing in deze applicatie wordt beheerd door React Router. Het maakt het mogelijk om verschillende pagina's en componenten weer te geven op basis van de URL van de applicatie. Dit wordt bereikt door een router-configuratie die routes, paden en bijbehorende componenten definieert.
* Belangrijke Kenmerken van de Routing
  * createBrowserRouter: De applicatie gebruikt createBrowserRouter om een router te configureren die geschikt is
  * Hoofdroute (Root): Het hoofdelement is Root, dat fungeert als de basis van de applicatie.
  * Nestelen van Routes: Routes kunnen genest zijn (bijv. /auth, /my/stations)
  * Routes en bijbehorende componenten: elke route wijst naar een specifieke pagina of component, zoals Home, About, of Login.

## Communicatie met de backend
   * De backend-URL wordt beheerd via een omgevingsbestand (.env). Dit maakt het eenvoudig om te schakelen tussen ontwikkel-, staging- en productieomgevingen.
Voorbeeld: In het .env-bestand staat de URL van de backend:env: VITE_BACKEND_API_URL=http://localhost:8082/api.

Deze waarde wordt in de frontendcode gebruikt via import.meta.env.VITE_BACKEND_API_URL. Hiermee wordt de basis-URL van de backend ingesteld.
   *  Gebruik van Axios voor API-verzoeken
De frontend maakt gebruik van Axios, een populaire HTTP-client, om API-verzoeken naar de backend te sturen. Axios wordt geconfigureerd met de basis-URL en headers.

Configuratie:


```javascript
import axios from "axios";

const { VITE_BACKEND_API_URL } = import.meta.env;

export const backendApi = axios.create({
    baseURL: VITE_BACKEND_API_URL,
    headers: { 'Content-Type': 'application/JSON' }
});
```
Hierdoor kunnen API-verzoeken eenvoudig worden gedaan met korte en overzichtelijke code:
```javascript
backendApi.get("/stations")
    .then(response => console.log(response.data))
    .catch(error => console.error(error));
```

# Backend

## Gebruikte technologieën

* Java
* Springboot
* Maven
* SQL
* Lombok
* JUnit
* Mockito


## Structuur
Hieronder wordt de structuur van je backend-project uitgelegd
### Bestandsindeling
* Config: de map config bevat alle configuratieklassen van het project. Deze klassen zijn verantwoordelijk voor het beheren van de algemene instellingen, zoals beveiliging, CORS, JWT-verwerking en de configuratie van applicatiecomponenten.
* Exception: de map exception in het backend-project bevat alle klassen die gerelateerd zijn aan het omgaan met fouten en uitzonderingen.
* Features: De features map bevat de kernfunctionaliteiten van de backend, waarbij elke submap een specifiek domein of een specifieke functionaliteit vertegenwoordigt. Dit maakt de applicatie modulair en overzichtelijk.

Elke feature heeft een eigen map waarin de volledige component wordt beheerd. Binnen deze map bevindt zich een submap genaamd 'endpoint', waarin zowel de controller als de DTO's worden opgeslagen.