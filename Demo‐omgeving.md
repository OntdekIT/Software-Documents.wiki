# Demo-omgeving voor Stakeholder

Deze directory bevat de demo-omgeving voor de stakeholder om de applicatie eenvoudig op te starten. De omgeving haalt automatisch de nieuwste Docker images op vanuit GitHub Container Registry (GHCR).

## Bestanden

### `.env`
Bevat alle omgevingsvariabelen voor database, mail server, root gebruiker en frontend API.

**Belangrijk voor toekomstige ontwikkelaars:**
- Voeg **altijd** nieuwe environment variabelen toe aan dit bestand wanneer je ze toevoegt aan ontwikkel/productie `.env` bestanden
- Anders werkt de demo niet voor de stakeholder

### `docker-compose.yml`
Orchestreert drie services:
- **Database** (MariaDB op poort 3306)
- **Backend** (Spring Boot op poort 8082, `ghcr.io/ontdekit/climatechecker-backend:latest`)
- **Frontend** (Vite/React op poort 5173, `ghcr.io/ontdekit/climatechecker-frontend:latest`)

Services starten automatisch in de juiste volgorde via health checks en `depends_on`.

### `Start.bat`
Dit is het **enige bestand dat de stakeholder ziet** (andere bestanden zijn hidden).

Functionaliteit:
- Controleert of Docker draait en start het automatisch indien nodig
- Detecteert updates door lokale en remote image versies te vergelijken
- Voorkomt dubbele starts
- Opent automatisch browser naar `http://localhost:5173`
- Toont duidelijke Nederlandse foutmeldingen

## CI/CD Integratie

Deze demo-omgeving is onderdeel van de CI/CD pipeline:

```
Code Push → GitHub Actions → Build & Test → Docker Image → GHCR → Demo Environment
```

Het `Start.bat` script detecteert automatisch nieuwe versies en biedt updates aan.

## Toekomstige Verbetering: Rollback Functionaliteit

**Stakeholder vraag:** Mogelijkheid om terug te gaan naar een eerdere versie als de nieuwste niet werkt.

**Status:** Versie tags zijn al geïmplementeerd in CI/CD pipeline.

**Nog te doen:**
1. Versie selectie menu toevoegen aan `Start.bat`
2. Beschikbare versies ophalen via `docker image ls` of GHCR API
3. Specifieke versie tags kunnen selecteren (bijv. `v1.2.3` i.p.v. `latest`)
4. Image tags dynamisch overschrijven in docker-compose

## Gebruik voor Stakeholder

**Opstarten:**
1. Zorg dat Docker Desktop draait
2. Dubbelklik `Start.bat`
3. Bij updates: kies of je wilt updaten
4. Applicatie opent automatisch in browser

**Stoppen:** Sluit het command window

## Troubleshooting Checklist

- [ ] Docker Desktop gestart en volledig opgestart (kan 30-60 sec duren)
- [ ] Poorten 3306, 8082 en 5173 niet in gebruik
- [ ] `.env` variabelen correct ingevuld
- [ ] Internetverbinding actief (voor image downloads)
- [ ] GHCR toegang gecontroleerd

---

## Voor Ontwikkelaars: Demo Update Workflow

Wanneer je wijzigingen aanbrengt die de demo-omgeving beïnvloeden:

1. **Environment variabelen:** Voeg nieuwe variabelen toe aan `Demo/.env`
2. **Docker configuratie:** Test wijzigingen in `docker-compose.yml` lokaal
3. **Dependencies:** Controleer of nieuwe dependencies compatibel zijn met Docker images
4. **Test de demo:** Voer `Start.bat` uit om de stakeholder-ervaring te testen
5. **Documenteer:** Update deze README bij significante wijzigingen

**Let op:** De demo haalt automatisch de `latest` tags van GHCR. Zorg dat je workflow `main` branch images als stabiel markeert.

---

**Laatst bijgewerkt:** s3nj25 (Januari 2026)  
**Ontwikkelaar:** Jorn Broers
**Git commit referentie:** 62c573