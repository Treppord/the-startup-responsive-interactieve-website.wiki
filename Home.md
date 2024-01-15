# Dept Weather Planner

## Inleiding

Dit document beschrijft het proces van de devlife cycle van de website.

## Bouwen

### Versiebeheer

We hebben gebruik gemaakt van Git voor versiebeheer. De repository is opgezet met branches voor verschillende functionaliteiten, zoals `main`, `feature/design`, en `feature/testing`.

```bash
git checkout -b feature/design
```

## Design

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