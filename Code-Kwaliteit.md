We willen graag dat de goede kwaliteit code hebben in dit project en dat het ook zo gehouden wordt door de volgende groepen die hier aan werken.

# Statische code analyse
Binnen onze backend-repository is een CI/CD pipeline ingericht die te vinden is in de map .github. In deze map staan alle workflows die gebruikt worden voor het automatiseren van verschillende processen binnen de softwareontwikkeling.

Een belangrijke workflow is te vinden in het bestand sonarqube.yml. Deze workflow wordt automatisch uitgevoerd bij elke push naar de repository. De pipeline voert de volgende stappen uit:

Buildcontrole: Controle of de backend succesvol gebouwd kan worden.

Unittests: Automatisch uitvoeren van unittests om te controleren of bestaande functionaliteit blijft werken.

Statische code-analyse: De code wordt geanalyseerd op kwaliteit en potentiële fouten via [SonarCloud](https://sonarcloud.io/).

De resultaten van deze analyse worden automatisch doorgestuurd naar SonarCloud, waar je inzicht krijgt in zaken zoals code smells, bugs, technische schuld en testdekking.

## Let op
We maken momenteel gebruik van de gratis versie van SonarCloud. Deze versie voert alleen analyses uit op de main branch. Er is overleg nodig met Sander om te bespreken of:

De huidige main hernoemd kan worden naar bijvoorbeeld productielijn.
We structureel de main branch gaan gebruiken voor integratie met SonarCloud.

# Alternatieve tools
Het staat teams vrij om gebruik te maken van een andere tool voor statische code-analyse, zolang dit afgestemd wordt met het team en consistent wordt doorgevoerd. Vergeet daarbij niet:

Overleg wijzigingen altijd met het team.

Documenteer je keuze en werkwijze in deze Git Wiki, zodat ook toekomstige projectgroepen op dezelfde manier kunnen werken.

Zorg ervoor dat de pipeline en documentatie altijd actueel en bruikbaar blijven.




# Eisen aan Codekwaliteit
Om de kwaliteit van onze codebase te waarborgen, hanteren we binnen het project enkele minimale eisen die automatisch worden gecontroleerd via SonarCloud (of een gelijkwaardige tool). Deze eisen zijn bedoeld om de leesbaarheid, onderhoudbaarheid en veiligheid van de code op een hoog niveau te houden.

Minimumeisen:
0 Security Issues
Er mogen geen beveiligingsproblemen aanwezig zijn in de code. Kwetsbaarheden moeten direct worden opgelost voordat code samengevoegd wordt met de main.

0 Bugs
Er mogen geen bugs worden gerapporteerd door de statische analyse. Elke melding moet worden onderzocht en verholpen.

Maximaal 10 Code Smells per commit/push
We streven naar maximaal 10 code smells per wijziging. Hoewel code smells niet altijd direct leiden tot fouten, zijn het indicaties van suboptimale code die op termijn voor problemen kunnen zorgen. Houd dit dus goed in de gaten en los ze zoveel mogelijk op.

Waarom deze eisen?
Deze normen zorgen ervoor dat de code die wordt gepusht van hoge kwaliteit is, makkelijk te onderhouden blijft, en geen onnodige technische schuld opbouwt. Door deze richtlijnen consequent toe te passen, bouwen we samen aan een robuust en professioneel systeem dat klaar is voor productiegebruik.

Bij het overschrijden van deze drempels is het belangrijk dat het team in overleg gaat en bepaalt of de code daadwerkelijk doorgevoerd mag worden of eerst moet worden verbeterd.

