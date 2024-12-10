# Introductie

Om de softwarekwaliteit van het project te waarborgen en om stappen in het ontwikkelproces te versoepelen zal er een CI/CD pipeline met GitHub actions opgezet worden. Met een CI/CD pipeline kan het testen en deployen van de applicatie automatisch verlopen, waardoor je als ontwikkelaar meer tijd hebt voor andere dingen. Op deze pagina zal verder uitgelegd worden hoe de CI/CD pipeline van iedere repository eruit zal zien.


# Backend

## Jobs

### 1. Build and test

1. build - compileert het project
2. run unit tests - voert de unittests uit die in het project zitten.
3. static code analysis - analyseert de kwaliteit en veiligheid van de code.

### 2. Release

1. build - maakt een docker image van het project
2. release - uploadt de docker image naar Docker HUB.


### 3. Deploy

De deploy job zal het project naar een productiesysteem deployen op het moment dat deze van pas gaat komen.


## Triggers

De volgende triggers dienen in de CI/CD pipeline te worden gebruikt:

* Commits naar `main`: Voert alle jobs uit.
* Pull requests naar `main`: Voert enkel de job `build and test` uit.
* Commits naar `s3nj24_dev`: Voert de jobs `build and test` en `release` uit.
* Pull requests naar `s3nj24_dev`: Voert de jobs `build and test` uit.


# Frontend

## Jobs

### 1. Build and test

1. build - compileert het project
2. run unit tests - voert de unittests uit die in het project zitten.
3. static code analysis - analyseert de kwaliteit en veiligheid van de code.

### 2. Release

1. build - maakt een docker image van het project
2. release - uploadt de docker image naar Docker HUB.


## Triggers

* Commits naar `main`: Voert alle jobs uit.
* Pull requests naar `main`: Voert enkel de job `build and test` uit.
* Commits naar `s3nj24_dev`: Voert de jobs `build and test` en `release` uit.
* Pull requests naar `s3nj24_dev`: Voert de jobs `build and test` uit.


![cocker](https://github.com/user-attachments/assets/b3963cdf-5ca0-4a4a-be1e-65b306bca121)
