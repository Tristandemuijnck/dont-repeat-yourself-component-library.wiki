Dit project is begonnen met het maken van een projectplan. We hebben de devlife-cycle besproken in teams.

![image](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/assets/112861166/0cae2895-980a-4e90-9a7b-b8e73d64c1f6)

Hieronder omschrijven we wat we van plan zijn binnen iedere fase van de dev life-cycle. 

# Analyseren
Tijdens de analysefase beginnen we met het inventariseren van gegeven feedback gedurende de vorige sprint review met de opdrachtgever. Aan de hand van deze inventarisatie kunnen we nieuwe taken opzetten en verdelen.

Naast het verwerken van feedback kijken we ook al vooruit naar de bouwfase. Wat voor code conventies gaan we gebruiken? Wie maakt welk onderdeel?

- Mogelijk eerst testen voor analyse. Uitkomst device tests/user test -> resultaten verwerken. Bugs inventariseren en onderzoeken/reproducen. 

# Ontwerpen
Weinig tot geen ontwerpen, omdat we verder gaan waar we gebleven zijn.
Mocht er toch een verandering gemaakt moeten worden, maken wij dit in Figma.

# Bouwen
Alle componenten die vorige sprint zijn gemaakt, voegen wij nu samen in 1 component library. Onderdeel van het maken van de component library is het opzetten van een nieuw project met Svelte.

Wij maken gebruik van VS code om te coderen. Ook gebruiken wij Insomnia om de API responses te testen voordat we deze implementeren in de code.

Ook maken wij gebruik van de volgende code conventies: 
- Naming van JS variables/functions gaan volgens camelCase.
- Css volgt BEM methode.
- Tabbing spacing staat op 4 spaces
- Gebruik maken van semi-colons.
- Comments schrijven bij nieuwe stukjes code. Bij functies: beschrijf wat de functie doet in 1 line en schrijf regelmatig comments als er iets wordt toegevoegd aan de functie. Bij nieuwe section html: Beschrijf wat de section inhoud, kort en bondig.
- Vaste structuur van CSS met behulp van stylelint.

# Integreren
De website wordt gehost met Netlify. Verder maken wij gebruik van commits om functies toe te voegen aan de codebase en mergen wij branches als er een nieuwe functie klaar is voor productie. 

Mergen wordt samen gedaan en wordt gereviewed door 2 personen.

# Testen
Om de website te testen maken wij gebruik van een usertest die wij op verschillende devices uitvoeren. (Lees: Desktop, Tablet & Mobile). Ook testen we op verschillende browsers. (Firefox, chrome, safari) Verder hebben wij tijdens een meeting met de opdrachtgever ook een testsessie waar de opdrachtgever de website kan testen en feedback kan geven.