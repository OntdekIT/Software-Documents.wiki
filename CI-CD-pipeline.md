## CI/CD Pipeline

Om de softwarekwaliteit van het project te waarborgen en om stappen in het ontwikkelproces te versoepelen wordt een CI/CD pipeline met GitHub Actions gebruikt. Deze pipeline automatiseert bouwen, testen en publiceren van de frontend en backend.

### Repositories
- **Frontend Repository**: `OntdekIT/Software-FrontEnd` (bevat `.github/workflows/ghcr.yml`)
- **Backend Repository**: `OntdekIT/Software-BackEnd` (bevat `.github/workflows/ghcr.yml`)
- **Documents Repository**: `OntdekIT/Software-Documents` (bevat `.github/workflows/Publish.yml`)

---

## Frontend Pipeline

De frontend-pipeline is geconfigureerd in `Software-FrontEnd/.github/workflows/ghcr.yml`.

### Overzicht
Belangrijke kenmerken:
- **Node versie**: 22 (via `actions/setup-node@v4`)
- **npm caching**: Ingeschakeld voor snellere builds
- **Registry**: `ghcr.io` (GitHub Container Registry)
- **Automatische semver-tagging**: Gebruikt WyriHaximus acties voor tag creation en push

### Jobs

#### 1. Build and test
**Doel**: Verifiëren dat de applicatie bouwt en de tests/linter geen blocking fouten geven.

Stappen:
1. Checkout repository (`actions/checkout@v4`)
2. Set up Node.js (`actions/setup-node@v4`, node-version: 22, cache: npm)
3. Install dependencies: `npm install`
4. Run linter: `npm run lint` (met `continue-on-error: true` zodat lint-waarschuwingen geen volledige fail veroorzaken)
5. Build application: `npm run build`
6. Run unit tests: `npm test` of `npm run test`

#### 2. Test Docker image
**Doel**: Verificatie dat de gebouwde Docker-image start en de frontend serveert.

Stappen:
1. `docker build -t climatechecker-frontend .`
2. `docker run -d --name test-frontend -p 3000:5173 climatechecker-frontend`
3. Poll HTTP endpoint op `http://localhost:3000` tot 200 of time-out; bij fail: `docker logs` en exit non-zero
4. Verwijder tijdelijke container

#### 3. Release
**Doel**: Maak een versie-tag, tag de Docker-image en push naar GHCR.

Stappen:
1. Bepaal vorige Git-tag en bereken volgende semver (WyriHaximus/github-action-get-previous-tag en WyriHaximus/github-action-next-semvers)
2. Maak en push nieuwe Git-tag (`git tag <version>` en `git push origin <version>`)
3. Log in op GHCR (`docker/login-action@v3` met `GITHUB_TOKEN`)
4. Tag Docker-image:
   - `ghcr.io/<owner>/climatechecker-frontend:<version>`
   - `ghcr.io/<owner>/climatechecker-frontend:latest`
5. Push beide tags naar GHCR

**Notitie**: Pipeline heeft permissies `contents: write` en `packages: write` nodig.

#### 4. Deploy
Deploy wordt later toegevoegd wanneer productie-omgevingen beschikbaar zijn. Deze job zal veilig authenticated deployen naar het productiesysteem.

### Triggers

De workflow luistert naar push- en pull_request-events voor de volgende branches:
- `main`
- `develop`
- `s3nj25`
- `s3nj25_dev`

**Gewenst gedrag**:
- **Commits naar `main`**: Voert alle jobs uit (build/test, image-test, release)
- **Pull requests naar `main`**: Voert enkel de job *Build and test* uit
- **Commits naar `s3nj25_dev` (feature/dev-branch)**: Voert *Build and test* en *Release* uit
- **Pull requests naar `s3nj25_dev`**: Voert *Build and test* uit
- **Commits naar `develop`**: Zelfde gedrag als `main` (alle jobs)
- **Pull requests naar `develop`**: Zelfde gedrag als `main` (alleen build and test)

### Belangrijke opmerkingen
- De huidige workflow pusht Docker-images naar GHCR (niet Docker Hub)
- Linter draait met `continue-on-error: true` om builds niet direct te breken bij lint-waarschuwingen; overweeg strictere handhaving voor productie

---

## Backend Pipeline

De backend-pipeline is geconfigureerd in `Software-BackEnd/.github/workflows/ghcr.yml`.

### Jobs

#### 1. Build and test
1. **build** - Compileert het project met Maven (JDK 21)
2. **run unit tests** - Voert de unit tests uit met behulp van een CI MariaDB service (`climatechecker_test`)
3. **container / integration health tests** - Bouwt een Docker image, start een kleine `docker compose` test stack (backend + MariaDB), wacht tot de backend `Started ClimateCheckerApplication` rapporteert en laat de job falen als de applicatie niet opstart

*Opmerking: Statische code-analyse maakt geen deel uit van het huidige workflow bestand.*

#### 2. Release
1. **build** - Bouwt een Docker image en labelt deze met de volgende semantische versie
2. **release** - Creëert en pusht een nieuwe Git tag, logt in op GitHub Container Registry (GHCR) en pusht de image naar `ghcr.io/{owner}/climatechecker-backend:{versie}` en `:latest`

*Opmerking: De release stappen worden alleen uitgevoerd bij push events (de workflow controleert `if: github.event_name == 'push'`).*

#### 3. Deploy
De deploy job is een placeholder en zal uitgevoerd worden wanneer een productie deployment proces vereist is.

### Triggers

De workflow geconfigureerd in `ghcr.yml` luistert naar pushes en pull requests voor de branches:
- `main`
- `develop`
- `s3nj25`
- `s3nj25_dev`

**Beoogd trigger gedrag**:
- **Commits naar `main`**: Voert alle jobs uit (build & test, release)
- **Pull requests naar `main`**: Voert alleen `build and test` uit
- **Commits naar `s3nj25_dev` en `develop`**: Voert `build and test` en `release` uit
- **Pull requests naar `s3nj25_dev` en `develop`**: Voert alleen `build and test` uit

*Implementatie detail: Release stappen worden beschermd door een event controle zodat ze niet uitgevoerd worden bij `pull_request` events.*

---

## Publish.yml - Proof of Concept (Niet Functioneel)

In de `Software-Documents` repository staat een `Publish.yml` workflow. Dit is een **niet-functioneel prototype** dat als proof-of-concept is ontwikkeld.

### Doel van de POC
Het idee was om de frontend en backend workflows te combineren in één centrale workflow, met als voordelen:
- End-to-end (E2E) testing tussen frontend en backend
- Gecoördineerde releases van beide applicaties
- Gecentraliseerd versioning
- Mogelijkheid om beide Docker images tegelijk te testen

### Huidige Status
Deze workflow is niet af en niet functioneel. Gebruik in plaats daarvan de individuele `ghcr.yml` workflows in de frontend en backend repositories.

### Voor Toekomstige Ontwikkeling
Als een volgende groep deze POC wil afmaken, zouden de volgende stappen nodig zijn:
1. Beide repositories (frontend en backend) checkout in dezelfde job
2. Build en test stappen voor beide applicaties
3. E2E test setup met beide applicaties draaiend (bijvoorbeeld met Docker Compose)
4. Gecoördineerde semver tagging voor beide repositories
5. Gelijktijdige push van beide Docker images naar GHCR

<img width="1092" height="885" alt="image" src="https://github.com/user-attachments/assets/06bc81fb-7ab0-40bb-9385-0928e7e01ab4" />

---

## Belangrijk voor volgende groepen

**LET OP**: De huidige CI/CD pipelines zijn specifiek geconfigureerd voor de s3nj25 groep. De branch namen `s3nj25` en `s3nj25_dev` zijn hardcoded in de workflow bestanden en **moeten aangepast worden** voor de volgende groep.

### Aanpassingen voor nieuwe groepen

Voordat een nieuwe groep met dit project begint, moeten de volgende wijzigingen worden doorgevoerd:

#### 1. Branch namen updaten in workflow bestanden

**In de Software-FrontEnd repository**:
- Bewerk `.github/workflows/ghcr.yml`
- Pas de branches aan in de `on:` sectie

**In de Software-BackEnd repository**:
- Bewerk `.github/workflows/ghcr.yml`
- Pas de branches aan in de `on:` sectie

**Voorbeeld aanpassing** (als je groep `s3vj26` heet):

```yaml
# OUD (s3nj25):
on:
  push:
    branches: ['main', 'develop', 's3nj25', 's3nj25_dev']
  pull_request:
    branches: ['main', 'develop', 's3nj25', 's3nj25_dev']

# NIEUW (s3vj26):
on:
  push:
    branches: ['main', 'develop', 's3vj26', 's3vj26_dev']
  pull_request:
    branches: ['main', 'develop', 's3vj26', 's3vj26_dev']
```

#### 2. Nieuwe branches aanmaken

Maak de volgende branches aan in **beide** repositories (Frontend en Backend):
- `s3vj26` (of je groepsnaam) - Branch vanaf `main`
- `s3vj26_dev` - Development branch voor je groep

#### 3. Git branching strategie

- Zie het document `s3nj24/Git branching strategie & richtlijnen.docx` voor de gehanteerde strategie
- Nieuwe groepen moeten hun eigen branch structuur opzetten volgens deze strategie

#### 4. GHCR toegang verifiëren

- Test de workflows door een kleine wijziging te pushen naar je dev branch

### Checklist voor nieuwe groepen

- [ ] `.github/workflows/ghcr.yml` aangepast in Software-FrontEnd repository
- [ ] `.github/workflows/ghcr.yml` aangepast in Software-BackEnd repository  
- [ ] Nieuwe groep-specifieke branches aangemaakt (`s3nj26`, `s3nj26_dev`)
- [ ] Test push naar dev branch om workflow te verifiëren
- [ ] GHCR toegang gecontroleerd

---

## Ontwikkel Workflow

1. Maak een feature branch aan vanaf `develop` of je groep-specifieke dev branch
2. Ontwikkel en test lokaal
3. Push je wijzigingen naar GitHub
4. Maak een Pull Request naar de juiste branch
5. Na goedkeuring en merge, trigger handmatig de publish workflow voor productie releases
6. Stakeholder kan de applicatie testen in de [Demo-omgeving](https://github.com/OntdekIT/Software-Documents/wiki/Demo%E2%80%90omgeving) en feedback geven over het product.


