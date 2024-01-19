# Dept Weather Planner

## Inleiding

Dit document beschrijft het proces van de devlife cycle van de website.


### User Story

1. Als gebruiker wil ik overzicht hebben over de activiteiten die ik over de gehele week kan plannen binnen Nederland.

2. Als gebruiker wil ik activiteiten kunnen bekijken en zien of ze mogelijk zijn.

## Bouwen


## Design

### Schetsen

<img src="https://i.imgur.com/QHAQNsp.jpg">

### Lettertypen en Kleuren

We hebben specifieke lettertypen geïntegreerd om een consistente en professionele uitstraling te behouden. Het gebruik van Lato-Light voor de bodytekst en Lato-Black voor koppen heeft bijgedragen aan een leesbare en aantrekkelijke presentatie.

Kleurkeuzes zijn gemaakt met aandacht voor visuele consistentie. De paarse tinten in het ontwerp weerspiegelen ons merk en zorgen voor een herkenbare uitstraling op elke pagina.

### Responsiviteit

Een belangrijk aspect van ons ontwerp was de responsiviteit. Met behulp van mediaqueries hebben we ervoor gezorgd dat de website er goed uitziet en goed presteert op verschillende apparaten, variërend van desktopcomputers tot mobiele telefoons.

```css
@media (max-width: 768px) {
  /* Aanpassingen voor kleinere schermen */
  .grid-container {
    grid-template-columns: 1fr;
  }
}
```

## Testing


### User Test

#### Tests

**1. De gebruiker kan overzichtelijk de huidige temperatuur vinden.**

_(User 1: De website heeft een overzichtelijke opmaak)_

_(User 2: De temperatuur sprong gelijk uit de website, dus heel overzichtelijk)_

**2. De gebruiker kan mogelijke activiteiten bekijken.**

_(User 1: Maak de knop van interactie nog duidelijker)_

_(User 2: Staat overduidelijk rechts met cursor aangepast en text.)_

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