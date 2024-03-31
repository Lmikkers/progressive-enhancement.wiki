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

1. Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen.
2. Schets het component en de interactie 
3. Laag 1: Onderzoek welke HTML je voor de _core functionaliteit_ nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).
4. Test deze HTML versie op verschillende browsers en devices.
5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.
6. Test deze “enhanced” versie op verschillende browsers en devices.
7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, `@supports` en feature detection.
8. Test deze “enhanced” versie(s) op verschillende browsers en devices.
9. Documenteer je experiment.