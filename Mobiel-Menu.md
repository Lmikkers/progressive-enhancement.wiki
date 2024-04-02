## 1. Beschrijving
Door op menu(hamburger) te drukken dat er een hamburger menu ter voorschijn komt.

Link naar component: https://lmikkers.github.io/progressive-enhancement/menu.html

## 2. Schets
<img width="650" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/7a9818fa-2125-4ebf-926d-b83420be292e">


## 3. Laag 1 `HTML`
Voor de core functionaliteit heb je alleen onderstaande `html` nodig, met een button en nav als menu. Ik heb op "CanIuse" gekeken en daar kwam uit dat `nav` en de andere `html` overal op werkt. De `a` button heeft een target link `#mobielMenu`, deze gaat naar de `nav id="mobielMenu"` 

``` html

<h1>Mobiel menu</h1>

<!-- Hint: Wat heb je nodig, als je op een klein scherm naar het menu wilt? -->
<a class="fdnd-button" href="#mobielMenu">Menu</a>

<nav id="mobielMenu">
	<ul>
		<li><a href="index.html">Home</a></li>
		<li><a href="faq.html">Veelgestelde vragen</a></li>
		<li><a href="switch.html">Switch control</a></li>
		<li><a href="menu.html">Mobiel menu</a></li>
		<li><a href="rating.html">Rating</a></li>
		<li><a href="carrousel.html">Carrousel</a></li>
		<li><a href="pickers.html">Favorieten picker</a></li>
		<li><a href="tabs.html">Tabbladen</a></li>
		<li><a href="file.html">File image upload met preview</a></li>
	</ul>
</nav>

```
## 4. Test `HTML`
Ik heb op de browserstack website gecontroleerd of deze html versie werkt op verschillende browser en devices en het werkt. 

<img width="650" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/866746af-384e-4593-9a9b-98bc2368128e">

## 5. Laag 2 `CSS`
Ik heb de basis css toegevoegd voor de styling. Ik heb gebruikt gemaakt van `:target`, zodat wanneer ik op de button "menu" klik, gaat hij naar target: `#mobielMenu`, waardoor ik de nav met die `id` kan stylen met `:target`. Verder heb ik de nav een `transform: translateX()` gegeven, zodat ik hier een transition aan kan geven. Ik deed dit eerst met `left`, maar daardoor kreeg ik geen mooie transition.

``` css

/* Hint: kijk eens naar :target */
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box	;
}
nav {
	position: fixed;
	top: 0;

	transform: translateX(-100%);
	background-color: var(--green);

	min-width: 18rem;
	height: 100vh;

	transition: transform 300ms ease-in-out;
}
nav:target {
	transform: translateX(0);
}
nav ul {
	list-style: none;
}
nav a {
	display: inline-block;
	width: 100%;
	padding: 1rem;

	font-weight: bold;
	text-decoration: none;
}
nav a:has(svg) {
	text-align: right;
}
nav ul li a:hover {
	color: var(--green);
	background-color: var(--blue);
}

```

## 6. Laag 6 Test `CSS`
Ik gebruik in mijn `css` `has()`, ik zag dat dit niet altijd goed werkt op Android browser, dus had ik hier naar gekeken. Het werkt op de nieuwe versies wel, maar op een oudere tablet zie ik dat het ook werkt (text-align: right, van de close icon)
<img width="650" alt="Scherm­afbeelding 2024-03-31 om 13 10 23" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/adf71026-4e36-4396-a391-7c6b70915a1a">

<img width="350" alt="Scherm­afbeelding 2024-03-31 om 13 16 06" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/50c54e51-1c72-47d9-ab38-002e3bafbe05">
<img width="350" alt="Scherm­afbeelding 2024-03-31 om 13 16 01" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/a5b07ea6-5722-484c-869b-a5cddb895c22">

<img width="450" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/6bb5e204-e4ea-4083-a0e0-ffd8b0c354d8">


## 7. Extra `CSS` & `JS`
Voor extra `css` & `js`, ga ik toevoegen dat de achtergrond wat donkerder wordt, net als het voorbeeld. Het is me gelukt, maar alleen als je op de menu en close button klikt, niet wanneer je ernaast klikt helaas.


``` js
/* Hint: dit component kan volledig met CSS, maar met JS kun je 'm helemaal afmaken */
var menuKnop = document.getElementById("menuKnop");
var main = document.querySelector('main');
var overlay = document.querySelector(".overlay");

var closeKnop = document.querySelector('.close');


menuKnop.addEventListener('click', bodyDarker);

function bodyDarker() {
	console.log('klikt op menu > body darker')

	main.classList.toggle('active')
}

closeKnop.addEventListener('click', bodyLighter);

function bodyLighter() {
	console.log('klikt op close > body lighter')

	main.classList.remove('active')
}

```

<img width="450" alt="Scherm­afbeelding 2024-03-31 om 14 12 40" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/9b401003-1acd-4a67-8967-6387c06a5787">
<img width="450" alt="Scherm­afbeelding 2024-03-31 om 14 12 49" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/74e07dca-0601-4873-96f4-3ce0521bc961">



## 8. Test Enhanced
Via browser stack heb ik verschillende browser getest en werkt het op die browsers, zoals Firefox, Google Chrome, Safari en Samsung internet.

<img width="650" alt="Scherm­afbeelding 2024-03-31 om 14 18 12" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/09d55d6e-5672-4d30-a0df-25c61b4da6ad">
<img width="650" alt="Scherm­afbeelding 2024-03-31 om 14 17 47" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/8588869a-aaaf-41dc-96fe-b7590bd18988">


***


## 8. Ipod test in de klas
Het menu werkt wel, maar gaat door de tekst heen, hij pakt de style niet van `:target`. 

Ik moest onderstaande `meta viewport`, toevoegen en nu werkt de font-size wel goed op mobiele devices. Dit miste nog in de `html` code
```html 

<meta name="viewport" content="width=device-width, initial-scale=1.0">

```



<img width="650" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/377363cc-fd48-4a62-a74e-8f2ba74e27ff">
