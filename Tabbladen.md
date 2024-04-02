## 1. Beschrijving
Met tabbladen kun je door op verschillende tabs te klikken, meer content zien die bij die tab hoort. Wanneer je op een andere tab klikt zie je alleen de content daarvan.

Link naar component: https://lmikkers.github.io/progressive-enhancement/tabs.html

## 2. Schets
<img width="650" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/7533dccb-9250-420f-a7df-64c475dd1f4c">


## 3. Laag 1 `HTML`
Ik heb de tabbladen in een `ul li` gezet met een `a` eromheen, met een `:target` link naar de info van de tabs. Bij de meeste heb ik de `id` op de `ol` gezet maar op de laatste heb ik er een `div` omheen gezet om het met elkaar te verbinden. Dit is de basic `html` zonder `css`, als ik `css` ga toevoegen ga ik kijken of ik het met deze `html` ga doen, of nog `divs` om de `ol` ga zetten. 

Ik heb er uiteindelijk `divs`, omheen gezet, dit was beter met de styling kwam ik achter.

``` html

<!-- Content -->
<ul>		
	<li><a href="#docentent">Docenten</a></li>
	<li><a href="#sprints">Sprints</a></li>
	<li><a href="#Gedragscriteria">Gedragscriteria</a></li>
	<li><a href="#openAvond">Open avond</a></li>
</ul>

<ol id="docenten">
	<li>Berat Zekaj</li>
	<li>Charley Muhren</li>
	<li>Cyd Stumpel</li>
	<li>Dorien Drees</li>
	<li>Joost Faber</li>
	<li>Justus Sturkenboom</li>
	<li>Koop Reijnders</li>
	<li>Krijn Hoetmer</li>
	<li>Sanne 't Hooft</li>
	<li>Suus ten Voorde</li>
</ol>

<ol id="sprints">
	<li>Your Tribe</li>
	<li>The Client</li>
	<li>All Human</li>
	<li>Look and Feel</li>
	<li>Fix the Flow</li>
	<li>The Startup</li>
	<li>Connect Your Tribe</li>
	<li>Server-Side Rendering</li>
	<li>The Web is for Everyone</li>
	<li>Performance Matters</li>
	<li>Connecting People</li>
	<li>Proof of Concept</li>
	<li>Your Tribe for Life</li>
	<li>Lose Your Head</li>
	<li>Choices, Choices</li>
	<li>Don't Repeat Yourself</li>
	<li>Back to Static</li>
	<li>Let's JAM</li>
	<li>Free Space</li>
	<li>Final Sprint</li>
</ol>

<ol id="Gedragscriteria">
	<li>Methodisch handelen
		<ol>
			<li>Kiest binnen projecten passende fases van de development-lifecycle.</li>
			<li>Combineert aangeboden principes en conventies op het gebied van frontend design en development.</li>
			<li>Houdt in beginnende mate rekening met de belangen van de eindgebruiker bij het realiseren van een oplossing voor een opdrachtgever.</li>
		</ol>
	</li>
	<li>Samenwerken
		<ol>
			<li>Werkt in teams, vraagt begeleiding waar nodig en geeft feedback aan teamleden.</li>
			<li>Draagt verantwoording voor eigen resultaten, verwerkt ontvangen feedback en wijst teamleden op hun verantwoording.</li>
			<li>Identificeert diversiteit binnen teams en handelt respectvol naar anderen.</li>
		</ol>
	</li>
	<li>Communiceren
		<ol>
			<li>Luistert en vraagt door, neemt wat een ander zegt serieus.</li>
			<li>Kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden.</li>
			<li>Documenteert op professionele wijze en houdt voortgang bij.</li>
		</ol>
	</li>
	<li>Probleemoplossend vermogen
		<ol>
			<li>Analyseert een vraag, signaleert knelpunten en volgt de aangeboden oplossingsrichting.</li>
			<li>Schetst om gedachten en processen te verkennen en abstracte begrippen over te brengen.</li>
			<li>Bedenkt en implementeert complexere frontend code en gebruikt daarbij API's en databases.</li>
		</ol>
	</li>
	<li>Lerend vermogen
		<ol>
			<li>Volgt aangeboden internationale ontwikkelingen in het vakgebied.</li>
			<li>Maakt aangeboden en zelf gevonden materie eigen en gebruikt dit bij leertaken, deelt ervaring binnen de squad.</li>
			<li>Kent eigen capaciteiten en beperkingen, vergelijkt dit met het vermogen van anderen en maakt dit bespreekbaar.</li>
		</ol>
	</li>
</ol>

<div id="openAvond">
	<p>Open avond 16 april</p>
	<p>Op de open dag proef je de sfeer en ontdek je hoe het is om aan de HvA te studeren. Je maakt kennis met studenten en docenten van de opleiding.</p>
	<p>Stel je vragen over studiekeuze, studeren met een functiebeperking en toelating op het studiekeuzeplein. Heb je nog vragen over de opleiding? We staan tijdens de open dag/avond klaar om al jouw vragen te beantwoorden.</p>
</div>

```
## 4. Test `HTML`
Ik heb het in verschillende browsers getest via browserstack en het werkt op de browsers.

<img width="650" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/1263140b-4332-4396-adde-97762971102b">

## 5. Laag 2 `CSS`
Ik heb de basis `css` toegevoegd, het lukte me niet om de actieve tab een `border` te geven, maar dit wil ik oplossen bij de extra `css & js`, want dat is nog niet perse nodig voor de core functionaliteit. Ik heb voor nu dat je op de tab drukt en dat je dan de content ziet die erbij hoort.

``` css

ul.tabs {
	list-style: none;
	display: flex;
	flex-direction: row;
}
ul.tabs li {
	padding: 1rem 0;
}
.tabs a {
	background-color: #fff;
	text-decoration: none;
	font-weight: bold;
	padding: 1.15rem;
	border: unset;
	border-bottom: 1px solid var(--blue);
}
.tabs a:hover {
	text-decoration: underline;
}
ul.tabs a:active,
.tabs a[href]:target {
	background-color: red;
	border: 1px solid var(--blue);
	border-bottom: 0;
	border-radius: 10px 10px 0px 0px;
}


div {
	width: 100%;
	padding: 2rem 2.5rem;

	border: 1px solid;
	border-radius: 0px 0px 10px 10px;

	display: none;
}
div:target {
	display: block;
}

```

## 6. Laag 6 Test `CSS`
Ik heb het in verschillende browsers en devices getest en op alle werkt het, alleen op Android, doet de `font-size` een beetje gek, soms groot en soms klein.

<img width="450" alt="Scherm­afbeelding 2024-04-01 om 22 24 00" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/4e07cd1d-c2c6-4c10-b580-9acf066d0a42">
<img width="450" alt="Scherm­afbeelding 2024-04-01 om 22 23 11" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/b3be153d-3c04-4697-8dab-9ccb03cde95b">

<img width="250" alt="Scherm­afbeelding 2024-04-01 om 22 29 51" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/daffc685-e8d3-43f5-b5f6-faddf0d92941">
<img width="450" alt="Scherm­afbeelding 2024-04-01 om 22 29 12" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/1063222b-db7e-4132-865e-95825f30be68">



## 7. Extra `CSS` & `JS`
Voor de extra `js & css` ga ik ervoor zorgen dat de actieve tab, dat die een style krijgt dat je ziet dat die actief is. Dit ga ik proberen op te lossen met `js`, door een active class mee te geven.

<img width="650" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/dc702dd9-f4d0-4d07-827a-d5f70336ecd0">

Ik heb het kunnen maken met `js`, door een active class te geven.

``` js
// zorgt ervoor dat je JavaScript alleen wordt uitgevoerd nadat alle HTML-content van de pagina is geladen
document.addEventListener("DOMContentLoaded", function() {

	var tabLinks = document.querySelectorAll(".tabs a");

	tabLinks.forEach(function(tabLink) {

		tabLink.addEventListener("click", function(event) {
			// Verwijder de active-klasse van alle tablinks
			tabLinks.forEach(function(link) {
				link.classList.remove("active");
			});

			// Voeg de active-klasse toe aan de geklikte tablink
			tabLink.classList.add("active");
		});

	});
});


```



## 8. Test Enhanced
...


1. Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is. Gebruik de demo video om een idee te krijgen.
2. Schets het component en de interactie
3. Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de 
   hints en content in de code die klaarstaat, MDN en CanIUse).
4. Test deze HTML versie op verschillende browsers en devices.
5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports.
6. Test deze “enhanced” versie op verschillende browsers en devices.
7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection.
8. Test deze “enhanced” versie(s) op verschillende browsers en devices.
