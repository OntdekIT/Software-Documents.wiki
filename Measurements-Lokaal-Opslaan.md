# 📊 Measurement lokaal opslaan – Documentatie

## 🔍 Doel
Het systeem haalt automatisch klimaatmetingen op van de externe **MeetJeStad-API**, filtert de metingen van de **afgelopen 24 uur**, koppelt ze aan bestaande of nieuwe stations, en slaat ze op in de **lokale database**.

---

## 🧱 Belangrijkste componenten

### ✅ `MeasurementDto`
- Bevat velden zoals `stationId`, `timestamp`, `temperature`, etc.
- Het veld `"id"` uit de API representeert eigenlijk het **stationId**, niet het measurementId.
- Dit wordt correct gemapt met `@JsonProperty("id")` naar `stationId`.

### ✅ `MeasurementService.GetDailyMeasurements(Instant timestamp)`
- Genereert een tijdsvenster van **24 uur vóór de opgegeven tijd** tot nu.
- Haalt alle metingen op via de MeetJeStad-API.

### ✅ `StationService.UpdateStationsInDatabase(Instant timestamp)`
Deze methode verwerkt de metingen als volgt (in de code bij stationService staat er ook bij elke lijn wat het doet):

1. 🛰️ **Ophalen van measurements van de afgelopen 24 uur**
   ```java
   List<MeasurementDto> measurements = measurementService.GetDailyMeasurements(timestamp);
   ```

2. 🧠 **Groepeer metingen per `stationId`**
   ```java
   Map<Long, List<MeasurementDto>> measurementsById = ...;
   ```

3. 🏗️ **Zoek bestaande stations op in de database**  
   Als een station niet bestaat, wordt automatisch een dummy aangemaakt met de station ID dat mist die later gevuld wordt. Als het station wel bestaat wordt deze stap overgeslagen.

4. 🔗 **Koppel metingen aan juiste stations**
   - Vermijd dubbele metingen per tijdstip.
   - Voeg metingen toe aan `stationDto.measurementDtoList`.

5. 🔄 **Converteer DTO’s naar entities** (`Station` en `Measurement`)
   - Gebruik `station.setMeasurementList(...)`
   - Gebruik `measurement.setStation(...)` voor de koppeling.

6. 💾 **Sla alles op in de database**
   ```java
   stationRepository.saveAll(stationEntities);
   ```

---

## ⏱️ Automatische uitvoering

In `StationMonitorService`:

```java
@PostConstruct
public void init() {
    scheduleCheck(); // voert periodiek checkMeasurements() uit
}
```

Elke 6 uur wordt de schedulecheck automatisch uitgevoerd om metingen op te halen en lokaal op te slaan. (voor debugging kan dit naar 10 secondes of minder):
```java
stationService.UpdateStationsInDatabase(Instant.now());
```