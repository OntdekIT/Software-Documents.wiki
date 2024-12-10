Om de code zo netjes en consistent mogelijk te houden wordt er aan iedere programmeur gevraagd om de regels in de code conventies te volgen. In het algemeen worden de standaard Java code conventies aangehouden. De code is in het Engels. Gebruik geen Nederlands of andere talen en houd het leesbaar voor iedereen.

# Java (backend)

### Bestands volgorde
* Packages
* Import
* Class / interface definities

### Classes / interfaces
* Classes worden geschreven in **PascalCase** (`MyClass`, `DataModel`)
* Interfaces mogen bijvoeglijke naamwoorden gebruiken (`Serializable`, `Runnable`)
* Interfaces hoeven **niet** met een I voor de naam

### Indentation & curly braces
Volg hierbij Java's code formattering. Onderstaand wordt een voorbeeld gegeven.

```Java
if (condition) {
    // Code block
} else {
    // Another code block
}
```

### Namen en variabelen
* Variabelen en methodes gebruiken **camelCase** (`myVariable`, `calculateTotal()`)
* Constants gebruiken **UPPERCASE_SNAKE_CASE** (`MAX_VALUE`, `DEFAULT_TIMEOUT`)

### Methodes
* De naam van methodes moeten beschrijvend zijn in **camelCase** (`calculateTotalAmount()`)
* Parameters moeten ook in **camelCase**
* Methodes dienen klein te blijven. Deel ze, indien nodig, op in kleinere methodes

### Comments
* Gebruik Javadoc comments om code te documenteren voor classes en methodes
* Gebruik korte inline comments voor kleine beschrijvingen
```Java 
// TODO: Method needs to do A, instead of B...
```

### White spaces
* Zet overal spaties tussen:
```Java
int Total = 10 + 20
```

### Error handling
* Gooi nooit zomaar exceptions of lege catch statements
* Gebruik betekenisvolle foutmeldingen

### Naam conventies
* Packages: altijd kleine letters
* Classes/Interfaces: altijd zelfstandige naamwoorden
* Boolean: gebruik voorvoegsels zoals 'is', 'has' of 'can' (`isValid`, `hasAccess`)
* Vermijd afkortingen tenzij algemeen bekend (zoals id, URL)

### DTO's
Er wordt onderscheid gemaakt in 2 soorten DTO's
* API endpoint DTO
* Persistentie DTO

Hanteer voor API endpoints de **REPR-pattern**. Dat staat voor `Request Endpoint Response`.
Een voorbeeld voor het ophalen van gebruikers:
```Java
public ResponseEntity<GetUserResponse> getAllUsers(@RequestParam GetUserRequest) {
    // logic here
}
```

# Javascript (frontend)

### Naam conventies
* Goed: `userEmail`, `isLoggedIn`
* Slecht: `x`, `temp`

* Gebruik **camelCase** voor variabelen, objecteigenschappen en methodes.
* Voorbeeld:
```Javascript
const userName = "John";
```

### Methodes
Gebruik werkwoorden om acties te beschrijven
* Goed: `handleSubmit`, `fetchData`
* Slecht: `doThing`, `tempFunc`
* Houdt methodes klein, splits indien nodig grotere methodes op in kleinere methodes

### Comments
* Gebruik comments spaarzaam en alleen als de code niet vanzelfsprekend is
* Schrijf comments in het Engels

### Error handling
* Gebruik `try... catch` bij asynchrone operaties om fouten te voorkomen
