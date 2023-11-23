# 🏗️ Setup 
De bouwfase is begonnen met het opzetten van de codebase. Ik zorg ervoor dat de juiste file structuur wordt gebruikt en ik installeer de laatste versie van Svelte.

```
npm create svelte@latest
```
[Project Setup](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/b14735a82024bf7c59662c2b6c88a36bc4f91666)

## Basis layout
Vervolgens heb ik de basis layout toegevoegd. Dit betreft de background met bijbehorende shapes, de header, de footer en global css zoals kleuren en fonts.

[Fonts & CSS](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/816d68c5826b84d38df4af80cbbd0b2f13a099c9)

<img src="https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/assets/43402897/9ed689e6-2e87-4760-a480-84aab078217a" width=600>


## Hygraph/Supabase connectie
Na het opzetten van de basis layout heb ik ervoor gezorgd dat er connectie is met Hygraph, zodat alle data kan worden opgehaald.

[Hygraph connectie](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/28ce8d82930a918579710e0848c1ae1655a3c16b) 

<img src="https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/assets/43402897/6f998eff-68a7-4411-b967-29d3ff44ec17" width=600>

Ook heb ik de connectie en benodigde session checkers voor Supabase in de code verwerkt. Deze connectie is nodig om bij te kunnen houden of een gebruiker is ingelogd. 

[Supabase & Sessions](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/60f22089123e503fb4351fafa29cdb03eabb1de5)

<img src="https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/assets/43402897/538cf83a-7a56-490e-b603-cc5ee68a4c9f" width=600>

# 🗝️ Login
De login functie omvat een formulier waar de gebruiker een email invult en het formulier verstuurd. Op het moment van versturen ontvangt de gebruiker een email met daarin een magic-link om in te loggen op de website. Dit zorgt ervoor dat er minder veiligheidsrisico's verbonden zitten aan het inloggen, omdat er geen wachtwoorden worden opgeslagen in de database.  

