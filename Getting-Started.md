<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Introductie</h1>
<p>Om je op weg te helpen met het opzetten van het project staan hier de stappen beschreven die je moet volgen.</p>
<h2>Inhoudsopgave</h2>
<p>[[<em>TOC</em>]]</p>
<h2>Over het project</h2>
<p>Ontdekstation organiseert samen met Bibliotheek Midden-Brabant workshops voor jong en oud die hun talenten kunnen ontdekken op het gebied van wetenschap en techniek. Er is een project opgezet om de temperatuur en luchtkwaliteit te meten. Er worden workshops gegeven voor het maken van een meetstation. Een meetstation verzamelt data en verstuurt die naar 'Meet je Stad'. Deze webapplicatie haalt de data weer op van de API van Meet je Stad. De gegevens worden overzichtelijk weergegeven op de homepagina van de MB-Ontdekt applicatie.</p>
<p>Het project bestaat uit twee repositories:</p>

Repository | Inhoud
-- | --
Software-BackEnd | Spring Boot API (Java 21), map ClimateChecker
Software-FrontEnd | React + Vite


<blockquote>
<p><code>docker compose down -v</code> verwijdert ook de datavolumes. Gebruik dit als je met een schone database wilt beginnen of als de migraties vastlopen — maar weet dat je alle lokale data kwijt bent.</p>
</blockquote>
<h2>Veelvoorkomende problemen</h2>
<h3><code>unable to prepare context: path ... Software-FrontEnd not found</code></h3>
<p>Docker kan de frontend niet vinden. Drie mogelijke oorzaken:</p>
<ul>
<li>Je draait <code>docker compose up</code> vanuit de verkeerde map. Het moet vanuit <code>Software-BackEnd/ClimateChecker</code>.</li>
<li>De frontend staat niet naast de backend, of heeft een andere mapnaam.</li>
<li>Je hebt de repository als ZIP gedownload en er zit een extra map tussen.</li>
</ul>
<p>Controleer met <code>docker compose config</code> welk pad Docker precies gebruikt.</p>
<h3><code>no configuration file provided: not found</code></h3>
<p>Je staat in de verkeerde map. Ga naar <code>Software-BackEnd/ClimateChecker</code>.</p>
<h3><code>ports are not available: ... 0.0.0.0:3306 ... bind</code></h3>
<p>Er draait al een MySQL of MariaDB op je eigen machine op poort 3306. Kijken wie dat is:</p>
<pre><code>netstat -ano | findstr :3306
</code></pre>
<p>Je kunt die service stoppen, maar eenvoudiger is de host-poort verleggen. De backend praat binnen het Docker-netwerk met <code>db:3306</code> en merkt hier niets van; de poortkoppeling is er alleen zodat jij er vanaf je eigen machine met een tool als DBeaver bij kunt.</p>
<p>Maak in <code>ClimateChecker</code> een bestand <code>docker-compose.override.yml</code>:</p>
<pre><code class="language-yaml">services:
  db:
    ports:
      - "3307:3306"
</code></pre>
<p>Docker Compose pakt dat bestand automatisch mee bovenop <code>docker-compose.yml</code>. Je verandert dus niets aan een bestand dat in git staat. Zet het wel in je <code>.gitignore</code>, want het is een persoonlijke afwijking voor jouw machine. De database is vanaf je eigen machine dan bereikbaar op poort 3307.</p>
<h3><code>Socket fail to connect to host:address=(host=localhost)(port=3306). Connection refused</code></h3>
<p>De backend probeert de database in zijn eigen container te vinden. In <code>application.properties</code> staat een terugvalwaarde:</p>
<pre><code>spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:mariadb://localhost:3306/your_database_name}
</code></pre>
<p>Krijgt de container geen <code>SPRING_DATASOURCE_URL</code> mee, dan valt hij terug op <code>localhost</code> en faalt hij pas veertig regels stacktrace later. Controleer met <code>docker compose config</code> of de variabele wel doorkomt, en of er <code>db</code> in staat.</p>
<h3>De smtp-container blijft herstarten</h3>
<pre><code>You need at least one mail account to start Dovecot (120s left for account creation before shutdown)
</code></pre>
<p>De <code>docker-mailserver</code> wil een mailaccount voordat hij start. Voor lokale ontwikkeling heb je hem niet nodig; met <code>USE_REAL_MAILSERVER=false</code> verstuurt de backend toch geen mail. Start alleen wat je nodig hebt:</p>
<pre><code>docker compose up --build db backend frontend
</code></pre>
<h3>De backend start, maar de frontend krijgt geen data</h3>
<p>Controleer <code>VITE_BACKEND_API_URL</code> in je <code>.env</code>. Die moet <code>http://localhost:8082/api</code> zijn — de browser roept dit adres aan, dus een servicenaam als <code>backend</code> werkt hier niet.</p>
<h2>Ontwikkelen zonder Docker</h2>
<p>Wil je de backend vanuit IntelliJ debuggen, dan draai je de database wel in Docker maar de applicatie erbuiten.</p>
<h3>Dependencies configureren</h3>
<p>Backend: <code>mvn clean install</code></p>
<p>Frontend: <code>npm install</code></p>
<h3>Run configuration</h3>
<p>Geef in je run configuration een environment variable file op. Gebruik hiervoor een aparte <code>.env</code> waarin <code>SPRING_DATASOURCE_URL</code> naar <code>localhost</code> wijst in plaats van naar <code>db</code>, want buiten Docker bestaat de servicenaam <code>db</code> niet:</p>
<pre><code class="language-dotenv">SPRING_DATASOURCE_URL=jdbc:mariadb://localhost:3306/ontdekstation013
</code></pre>
<p>Draait de Docker-database op poort 3307 vanwege een poortconflict, gebruik dan die poort.</p>
<p>In de projectroot van de backend staat ook <code>setup_backend.bat</code>, een menugestuurd script dat helpt bij het opzetten van een lokale omgeving zonder Docker (Java, Maven, Node en MariaDB installeren, en een <code>.env</code> genereren). Zie de README van de backend.</p>
<h2>flyway.conf (optioneel)</h2>
<p><strong>Locatie:</strong> <code>Software-BackEnd/ClimateChecker/flyway.conf</code></p>
<p>Om <a href="https://github.com/OntdekIT/Software-Documents/wiki/Databasemigraties">databasemigraties</a> op de commandline uit te kunnen voeren is het <code>flyway.conf</code> bestand vereist. In dezelfde directory staat <code>example.flyway.conf</code> dat als basis kan dienen. Let erop dat de gegevens in dit bestand moeten overeenkomen met je databaseconfiguratie.</p></body></html><!--EndFragment-->
</body>
</html># Introductie

Om je op weg te helpen met het opzetten van het project staan hier de stappen beschreven die je moet volgen.

## Inhoudsopgave

[[_TOC_]]

## Over het project

Ontdekstation organiseert samen met Bibliotheek Midden-Brabant workshops voor jong en oud die hun talenten kunnen ontdekken op het gebied van wetenschap en techniek. Er is een project opgezet om de temperatuur en luchtkwaliteit te meten. Er worden workshops gegeven voor het maken van een meetstation. Een meetstation verzamelt data en verstuurt die naar 'Meet je Stad'. Deze webapplicatie haalt de data weer op van de API van Meet je Stad. De gegevens worden overzichtelijk weergegeven op de homepagina van de MB-Ontdekt applicatie.

Het project bestaat uit twee repositories:

| Repository | Inhoud |
|---|---|
| [[Software-BackEnd](https://github.com/OntdekIT/Software-BackEnd)](https://github.com/OntdekIT/Software-BackEnd) | Spring Boot API (Java 21), map `ClimateChecker` |
| [[Software-FrontEnd](https://github.com/OntdekIT/Software-FrontEnd)](https://github.com/OntdekIT/Software-FrontEnd) | React + Vite |

Het `docker-compose.yml` staat in de **backend**, in de map `ClimateChecker`, en start beide projecten plus een database.

## Vereisten software

1. **Git:** Download een Git client (bijvoorbeeld GitKraken, GitHub Desktop)
2. **Java JDK:** Download [[Java JDK 21](https://www.oracle.com/java/technologies/downloads/#java21?er=221886)](https://www.oracle.com/java/technologies/downloads/#java21?er=221886)
3. **[Node.js](https://nodejs.org/en):** Download [Node.js](https://nodejs.org/en)
4. **Docker:** Download [[Docker Desktop](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/)
5. **[IntelliJ IDEA](https://www.jetbrains.com/idea/):** Download [IntelliJ IDEA](https://www.jetbrains.com/idea/). Dit is de aangeraden IDE voor dit project; je kunt gratis een licentie verkrijgen via het [[studentenplein](https://portal.fontysict.nl/Studentenplein/Shared%20Documents/JetBrainsResharperUltimate.pdf)](https://portal.fontysict.nl/Studentenplein/Shared%20Documents/JetBrainsResharperUltimate.pdf)

Java en Node heb je alleen nodig als je buiten Docker om wilt ontwikkelen of debuggen. Wil je de applicatie alleen draaien, dan is Docker Desktop genoeg.

## Projectstructuur opzetten

> **Lees dit eerst.** Het `docker-compose.yml` verwijst met een relatief pad (`../../Software-FrontEnd/`) naar de frontend. De mapnamen liggen daarmee vast. Hernoem ze niet en zet ze niet in aparte mappen, anders faalt de build met `unable to prepare context: path ... not found`.

Maak één projectmap aan en clone daarin **beide** repositories naast elkaar, met hun standaardnaam:

```
mkdir ontdekstation
cd ontdekstation
git clone https://github.com/OntdekIT/Software-BackEnd.git
git clone https://github.com/OntdekIT/Software-FrontEnd.git
```

Het resultaat moet er zo uitzien:

```
ontdekstation/
├── Software-BackEnd/
│   └── ClimateChecker/        <- hier staat docker-compose.yml
└── Software-FrontEnd/
```

**Clone de repositories, download ze niet als ZIP.** Een ZIP levert een map zonder git-historie op (vaak met een extra map ertussen, zoals `Software-FrontEnd-main`), waardoor de build faalt en je niet kunt committen of pushen.

**Kies een pad zonder OneDrive-synchronisatie.** Staat je project op het bureaublad of in Documenten, dan probeert OneDrive `node_modules` en `target` te synchroniseren. Dat is traag en geeft sync-conflicten. Een map als `C:\dev\ontdekstation` werkt prettiger.

### Met een git-client

Je kunt ook de link kopiëren en in de git-client de optie 'clone repository' kiezen. Let er dan op dat je de standaard mapnaam laat staan.

![afbeelding](https://github.com/user-attachments/assets/f7e5c0f9-a224-4d08-9ab8-4352b6cfcf93)

## Backend configureren

### Het .env bestand

**Locatie:** `Software-BackEnd/ClimateChecker/.env`

Dit bestand staat naast `docker-compose.yml`, want daar leest Docker Compose het. Het staat in `.gitignore` om gevoelige gegevens niet bloot te stellen, dus na het clonen ontbreekt het. **De echte waarden krijg je bij de overdracht** — vraag ze aan de vorige groep of aan de opdrachtgever.

Maak het bestand aan met deze inhoud:

```dotenv
# Database
SPRING_DATASOURCE_URL=jdbc:mariadb://db:3306/ontdekstation013
SPRING_DATASOURCE_SCHEME=ontdekstation013
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=<vraag op bij overdracht>

# Mail
USE_REAL_MAILSERVER=false
MAILSERVER_RELAY_HOST=<vraag op bij overdracht>
MAILSERVER_RELAY_PORT=587
MAILSERVER_RELAY_USER=<vraag op bij overdracht>
MAILSERVER_RELAY_PASSWORD=<vraag op bij overdracht>
MAIL_USERNAME=<vraag op bij overdracht>
MAIL_PASSWORD=<vraag op bij overdracht>

# Root user (waarmee je straks inlogt)
ROOT_USER_FIRSTNAME=Admin
ROOT_USER_LASTNAME=User
ROOT_USER_EMAIL=admin@example.com
ROOT_USER_PASSWORD=<verzin een wachtwoord>

# Frontend API
VITE_BACKEND_API_URL=http://localhost:8082/api
```

### Vier dingen die vaak misgaan

**`db` in plaats van `localhost` in `SPRING_DATASOURCE_URL`.** Binnen het Docker-netwerk bereikt de backend de database op de servicenaam `db`. Zet je daar `localhost`, dan zoekt de backend de database in zijn eigen container en krijg je `Connection refused`.

**`VITE_BACKEND_API_URL` blijft wél op `localhost`.** Die URL wordt aangeroepen door de browser van de gebruiker, niet vanuit een container, en jouw browser kent de naam `db` of `backend` niet.

> Vuistregel: **container naar container gebruikt servicenamen, browser naar backend gebruikt `localhost`.**

**`SPRING_DATASOURCE_USERNAME` moet `root` zijn.** Een andere gebruikersnaam werkt niet.

**Let op de bestandsnaam op Windows.** Kladblok plakt er ongevraagd `.txt` achter en Windows verbergt die extensie. Controleer met `Get-ChildItem -Force` in PowerShell of het bestand echt `.env` heet en niet `.env.txt`.

### Controleren of je .env klopt

Vanuit `Software-BackEnd/ClimateChecker`:

```
docker compose config
```

Dit toont de uitgerekende configuratie. Controleer of bij `SPRING_DATASOURCE_URL` de waarde `jdbc:mariadb://db:3306/ontdekstation013` staat en niet leeg is of `localhost` bevat. Is de waarde leeg, dan wordt je `.env` niet gevonden — sta je wel in de juiste map?

## Applicatie starten met Docker

Start Docker Desktop en wacht tot het icoon stilstaat. Ga dan naar de map met het compose-bestand:

```
cd Software-BackEnd/ClimateChecker
docker compose up --build
```

De eerste keer duurt dit een aantal minuten: Docker haalt de images op en bouwt de Maven-build en de frontend.

De database wordt automatisch geïnitialiseerd zodra je de applicatie in Docker draait. Flyway voert de migraties uit bij het opstarten van de backend.

Als alles draait:

| Onderdeel | Adres |
|---|---|
| Frontend | <http://localhost:5173/> |
| Backend API | <http://localhost:8082/> |
| Database | poort 3306 |

Inloggen doe je met het e-mailadres en wachtwoord dat je bij `ROOT_USER_EMAIL` en `ROOT_USER_PASSWORD` hebt ingevuld.

### Veelgebruikte commando's

| Commando | Wat het doet |
|---|---|
| `docker compose up --build` | Bouwen en starten |
| `docker compose up -d` | Starten op de achtergrond |
| `docker compose logs -f backend` | Logs van één container volgen |
| `docker compose down` | Stoppen |
| `docker compose down -v` | Stoppen **en de database leegmaken** |

> `docker compose down -v` verwijdert ook de datavolumes. Gebruik dit als je met een schone database wilt beginnen of als de migraties vastlopen — maar weet dat je alle lokale data kwijt bent.

## Veelvoorkomende problemen

### `unable to prepare context: path ... Software-FrontEnd not found`

Docker kan de frontend niet vinden. Drie mogelijke oorzaken:

- Je draait `docker compose up` vanuit de verkeerde map. Het moet vanuit `Software-BackEnd/ClimateChecker`.
- De frontend staat niet naast de backend, of heeft een andere mapnaam.
- Je hebt de repository als ZIP gedownload en er zit een extra map tussen.

Controleer met `docker compose config` welk pad Docker precies gebruikt.

### `no configuration file provided: not found`

Je staat in de verkeerde map. Ga naar `Software-BackEnd/ClimateChecker`.

### `ports are not available: ... 0.0.0.0:3306 ... bind`

Er draait al een MySQL of MariaDB op je eigen machine op poort 3306. Kijken wie dat is:

```
netstat -ano | findstr :3306
```

Je kunt die service stoppen, maar eenvoudiger is de host-poort verleggen. De backend praat binnen het Docker-netwerk met `db:3306` en merkt hier niets van; de poortkoppeling is er alleen zodat jij er vanaf je eigen machine met een tool als DBeaver bij kunt.

Maak in `ClimateChecker` een bestand `docker-compose.override.yml`:

```yaml
services:
  db:
    ports:
      - "3307:3306"
```

Docker Compose pakt dat bestand automatisch mee bovenop `docker-compose.yml`. Je verandert dus niets aan een bestand dat in git staat. Zet het wel in je `.gitignore`, want het is een persoonlijke afwijking voor jouw machine. De database is vanaf je eigen machine dan bereikbaar op poort 3307.

### `Socket fail to connect to host:address=(host=localhost)(port=3306). Connection refused`

De backend probeert de database in zijn eigen container te vinden. In `application.properties` staat een terugvalwaarde:

```
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:mariadb://localhost:3306/your_database_name}
```

Krijgt de container geen `SPRING_DATASOURCE_URL` mee, dan valt hij terug op `localhost` en faalt hij pas veertig regels stacktrace later. Controleer met `docker compose config` of de variabele wel doorkomt, en of er `db` in staat.

### De smtp-container blijft herstarten

```
You need at least one mail account to start Dovecot (120s left for account creation before shutdown)
```

De `docker-mailserver` wil een mailaccount voordat hij start. Voor lokale ontwikkeling heb je hem niet nodig; met `USE_REAL_MAILSERVER=false` verstuurt de backend toch geen mail. Start alleen wat je nodig hebt:

```
docker compose up --build db backend frontend
```

### De backend start, maar de frontend krijgt geen data

Controleer `VITE_BACKEND_API_URL` in je `.env`. Die moet `http://localhost:8082/api` zijn — de browser roept dit adres aan, dus een servicenaam als `backend` werkt hier niet.

## Ontwikkelen zonder Docker

Wil je de backend vanuit IntelliJ debuggen, dan draai je de database wel in Docker maar de applicatie erbuiten.

### Dependencies configureren

Backend: `mvn clean install`

Frontend: `npm install`

### Run configuration

Geef in je run configuration een environment variable file op. Gebruik hiervoor een aparte `.env` waarin `SPRING_DATASOURCE_URL` naar `localhost` wijst in plaats van naar `db`, want buiten Docker bestaat de servicenaam `db` niet:

```dotenv
SPRING_DATASOURCE_URL=jdbc:mariadb://localhost:3306/ontdekstation013
```

Draait de Docker-database op poort 3307 vanwege een poortconflict, gebruik dan die poort.

In de projectroot van de backend staat ook `setup_backend.bat`, een menugestuurd script dat helpt bij het opzetten van een lokale omgeving zonder Docker (Java, Maven, Node en MariaDB installeren, en een `.env` genereren). Zie de README van de backend.

## flyway.conf (optioneel)

**Locatie:** `Software-BackEnd/ClimateChecker/flyway.conf`

Om [[databasemigraties](https://github.com/OntdekIT/Software-Documents/wiki/Databasemigraties)](https://github.com/OntdekIT/Software-Documents/wiki/Databasemigraties) op de commandline uit te kunnen voeren is het `flyway.conf` bestand vereist. In dezelfde directory staat `example.flyway.conf` dat als basis kan dienen. Let erop dat de gegevens in dit bestand moeten overeenkomen met je databaseconfiguratie.