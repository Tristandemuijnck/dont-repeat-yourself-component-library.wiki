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

Het loginformulier verschilt van de vorige iteratie van dit project, omdat er nu gebruik wordt gemaakt van atomic design om het formulier in elkaar te zetten. Dit heeft ervoor gezorgd dat ik kleine aanpassingen moest doen om het formulier weer werkend te krijgen.

Ik maak nu gebruik van het LoginForm organism i.p.v. het formulier voluit de schrijven.

```html
<LoginForm formAction="?/send-magiclink" formMethod="POST" btnText="Inloggen"></LoginForm>
```

FormAction, formMethod en btnText zijn hierbij variables die kunnen worden aangepast naar de benodigdheden van het formulier. Het organism LoginForm bestaat dan vervolgens weer uit een FormField molecule en een Button atom.

```html
<form action={formAction} method={formMethod} use:enhance={handleSubmit} class:showLogin={showLogin}>
	<div class="form-content">
		<FormField
			iconSrc="/images/icons/email.svg"
			labelFor="email"
			labelText="Emailadres"
			inputType="text"
			inputPlaceholder="Vul hier uw emailadres in"
			inputName="email"
			inputId="email"
		></FormField>
	</div>

	<Button btnType="submit" on:click={toggleLogin} {btnText}></Button>
</form>
```
Als er nu een extra formfield nodig is kan deze simpel worden toegevoegd. Deze manier van werken zorgt ervoor dat code niet onnodig herhaald wordt. Ook zorg je er zo voor dat de styling overal hetzelfde blijft en je deze makkelijk kunt aanpassen.

[Login functie](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/5d20ec0b842c1cf244598ef6d6a0d967f07043ce)

## Aanpassing
Ik heb het formulier op een specifiek punt aan moeten passen, omdat deze anders niet correct zou werken. Zodra het formulier verstuurd wordt, komt er een ander venster in beeld met het bericht "Check uw email". Deze zat eerst op de button zelf en veranderde een aantal classes op basis van een `on:click` event.

```html
<Button btnType="submit" on:click={toggleLogin} {btnText}></Button>
```

Dit component wordt niet gezien als button, maar als verzameling van elementen. Daarom heeft het neerzetten van een on:click geen zin in dit geval. Ik heb dit opgelost door een `on:submit` eventlistener te gebruiken op het formulier zelf. Deze verandert nog steeds een aantal classes, maar omdat het hier gaat om een form html element i.p.v. een verzameling van elementen werkt de eventlistener hier wel.

```html
<form action={formAction} method={formMethod} use:enhance={handleSubmit} class:showLogin={showLogin} on:submit={toggleLogin}>
```
[Formulier verify fix](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-library/commit/5d0ca378b5db07f71a116c3577607e2f510e82fa)

# Upload
Het uploadformulier wordt gebruikt om een nieuwe werkvorm te uploaden. Dit kan natuurlijk al via Hygraph zelf met een formulier, maar de opdrachtgever wil graag dat docenten die geen toegang hebben tot Hygraph zelf ook een werkvorm kunnen uploaden.

## Front-end
Ik maak nu gebruik van het UploadForm organism i.p.v. het formulier voluit de schrijven. Dit bestaat weer uit verschillende molecules en atoms.
Tijdens het maken van dit formulier ben ik tegen een probleem aangelopen wat betreft het maken van aparte inputfield atoms. Een aantal input fields hebben meerdere attributen die meegegeven kunnen worden. Om ervoor te zorgen dat ik niet al te veel soorten atoms hoef aan te maken voor input fields heb ik er een aantal samen gegroepeerd. 

- StandardInput
  - StandardInput bevat de basis attributen, zoals type, placeholder, name, id en required.
- FileInput
  - FileInput bevat dezelfde attributen als een StandardInput, maar voegt hierbij accept en multiple toe. Deze twee attributen zijn belangrijk voor file input types.
- LimitedInput
  - LimitedInput voegt een maxlength optie toe aan StandardInput.
- SelectField
  - SelectField is compleet anders dan de andere input fields, omdat het hier gaat om een `<select>` i.p.v. een `<input>`. Deze SelectField gebruikt informatie afkomstig uit Hygraph om een lijst te maken met opties.

Om ervoor te zorgen dat het SelectField dynamisch beschikbaar is, zal de door te geven data omgevormd moeten worden naar een specifieke format. Zo moet de array bestaan uit de volgende structuur:

```js
{id: "Foo", titel: "Bar"}
```

Dit is belangrijk, omdat de <option> van het selectelement een id field en een titel field verwacht.

```html
<option value={option.id}>{option.titel}</option>
```

Het omvormen van de keys kan gedaan worden met de `map` functie binnen javascript.
```js
const correctObject = oudObject.map(({
        email: titel,
        ...rest
    }) => ({
        ...rest,
        titel
    }))
``` 

## Directus test
Het uploaden van het formulier, en dan het uploaden van assets specifiek, was binnen Hygraph een probleem, omdat ik een File instance Blob terugkreeg en ik niet wist hoe ik deze kon uitlezen. Ik heb vervolgens gekeken naar alternatieven voor Hygraph en ben toen bij Directus uitgekomen. Ik heb Directus 2 sprints geleden ook al gebruikt tijdens de leertaak choices-choices-the-tech-stack. Hierbij heb ik Astro in combinatie met Directus gebruikt en dat beviel mij toen erg goed.

Ik heb een docker image opgezet, waardoor ik Directus lokaal kan runnen. Dit heeft als reden dat de cloud versie betaalt is. Vervolgens heb ik in de [documentatie van Directus](https://docs.directus.io/reference/files.html#upload-a-file) gezocht naar het uploaden van files. Hier kwam ik een methode tegen waarbij de Directus SDK gebruikt wordt. Na het instellen van de juiste permissions via het admin dashboard ben ik erin geslaagd om een file te uploaden naar Directus. Hiermee heb ik het eerste obstakel van het uploaden naar Hygraph al overwonnen. Nu is het zaak om de response die ik terugkrijg van het uploaden van de file, te gebruiken bij een upload met de rest van de content uit het formulier. 