#### Tests

**1. De gebruiker kan overzichtelijk de huidige temperatuur vinden.**

_(User 1: De website heeft een overzichtelijke opmaak)_

_(User 2: De temperatuur sprong gelijk uit de website, dus heel overzichtelijk)_

_(User 3: Goed hoe het design van de website de temperatuur meteen laat zien)_

**2. De gebruiker kan mogelijke activiteiten bekijken.**

_(User 1: Maak de knop van interactie nog duidelijker)_

_(User 2: Staat overduidelijk rechts met cursor aangepast en text)_

_(User 3: De activiteiten mogen iets meer uitgeschreven worden maar over het algemeen wel duidelijk)_

#### Scenario's

1. Je wilt met de familie een bbq plannen voor vrijdag maar wilt graag weten of dat een goede activiteit is.

2. Je vrienden vragen of je mee gaat met schaatsen, maar je hebt geen zin in een warme schaats dag.

### Eenheidstesten

Een cruciaal onderdeel van ons ontwikkelproces was het uitvoeren van eenheidstesten om de functionaliteit van individuele componenten te waarborgen. Bijvoorbeeld, we hebben tests geschreven voor de functies die verantwoordelijk zijn voor het ophalen en weergeven van weergegevens.

```javascript
// Eenheidstest voor het ophalen van weergegevens
test('Haal weergegevens op voor een bepaalde stad', () => {
  const cityData = getWeatherData('Amsterdam');
  expect(cityData).toBeDefined();
  expect(cityData.name).toBe('Amsterdam');
  // Voeg hier verdere testen toe afhankelijk van de verwachte uitvoer
});
```