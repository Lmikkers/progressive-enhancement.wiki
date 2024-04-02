### Aanpak (per component)
Link naar component: https://lmikkers.github.io/progressive-enhancement/faq.html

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
Ik heb deze enhanced versie op verschillende browsers en devices getest. Als browsers heb ik getest op Edge, Firefox, Safari, Opera en Google Chrome. En voor de devices op Mac, Windows en IOS. 

Op alle browsers werkt het en ziet het eruit zoals het eruit hoort te zien.

<img width="400" alt="Scherm­afbeelding 2024-03-30 om 17 17 35" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/565f0dc5-71e6-4918-87f4-76c77d452875">
<img width="400" alt="Scherm­afbeelding 2024-03-30 om 17 17 09" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/21a6b6a5-253b-486f-8e39-abf1858760ae">
<img width="400" alt="Scherm­afbeelding 2024-03-30 om 17 16 42" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/42cc7ac2-0a51-4150-b557-7095aede9ee6">


## 7. Laag 3: Extra `CSS` & `JS`
Ik heb geen extra `css` & `js` toegevoegd.

## 8. Ipod test in de klas
Hij werkt op de Ipod, alleen het ziet er iets anders uit. Hij laat de kleuren niet zien en geeft de list-style-type weer die die eerst had. Verder werkt het wel, dus de core functionality is goed.

<img width="650" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/0b54c308-28c4-4520-b2d9-f2f15b264e42">



