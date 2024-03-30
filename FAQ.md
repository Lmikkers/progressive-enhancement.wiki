### Aanpak (per component)

## 1. Beschrijving

Met dit component kun je het in en uit klappen van een element om meer informatie te krijgen als mensen dit nodig denken te hebben, hierdoor ziet de site er geordend en overzichtelijk eruit. De core functionaliteit is het in en uit klappen van meer informatie.

## 2. Schets
Ik heb het voorbeeld na geschetst en daarbij de `HTML` erbij gezet die ik ga gebruiken, `<detail>` en `<summary>`.

<img width="650" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/14c087c9-fa2a-4d69-8ea2-42c186c7a57a">


## 3. Laag 1: `HTML`
Ik heb voor de core functionaliteit gekeken welke `html` ik nodig heb, zoals hierboven al genoemd gebruik ik, `<detail>` en `<summary>`. In de schets hierboven heb ik het ook genoteerd als soort van breakdownschets.

``` html

<details>
	<summary>Wat is frontend development?</summary>
	<div>
		<p>
                    Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt 
                    dus geen voorkennis nodig.
                </p>
	</div>
</details>

```

## 4. Test core functionaliteit
Ik heb de core html getest op de volgende browsers: Safari, Google Chrome en Firefox. Ik heb de browsers getest via de site: https://live.browserstack.com/dashboard. Op alle browsers ziet het er goed uit en werkt het.

<img width="650" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/655553fc-33b6-45ea-8663-88bacb362653">



## 5. Laag 2: `CSS`
Ik heb de `css` toegevoegd, ik hoefde daarvoor niet veel gekke `css` te gebruiken, vooral `nth-of-type` en één keer `display: flex` en voor de rest "normale" `css`.

``` css

details {
	width: fit-content;

	margin-bottom: 1rem;

	cursor: pointer;
}
details div {
	width: 50%;
	padding: 1rem;
	margin: 0;
	border-radius: 0px 10px 10px 10px;
}
details div p {
	margin: 0;
}
details summary {
	display: flex;
	gap: .5rem;
	width: fit-content;

	border: 1px solid #000;
	border-radius: 10px;
	padding: 1rem;
}
details summary img {
	width: 1rem;
	transition: .25s ease-in-out;
}
details[open] summary img {
	transform: rotate(45deg);
}
/* style als de detail open is */
details[open] summary {
	border: none;
	border-radius: 10px 10px 0px 0px ;
}
details[open]:first-of-type summary {
	background-color: var(--purple);
}
details[open]:nth-of-type(2) summary {
	background-color: var(--green);
}
details[open]:last-of-type summary {
	background-color: var(--yellow);
}

/* background van tekst eronder */
details[open]:first-of-type div {
	background-color: var(--purple);
}
details[open]:nth-of-type(2) div {
	background-color: var(--green);
}
details[open]:last-of-type div {
	background-color: var(--yellow);
}                 

```

## 6. Test `CSS`

## 7. Laag 3: Extra `CSS` & `JS`

## 8. Enhanced test
 
Het in en uit klappen van een element om meer informatie te krijgen.
1. Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen.
2. Schets het component en de interactie 
3. Laag 1: Onderzoek welke HTML je voor de _core functionaliteit_ nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).
4. Test deze HTML versie op verschillende browsers en devices.
5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.
6. Test deze “enhanced” versie op verschillende browsers en devices.
7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, `@supports` en feature detection.
8. Test deze “enhanced” versie(s) op verschillende browsers en devices.
9. Documenteer je experiment.