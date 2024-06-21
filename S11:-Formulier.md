### Aanpak (per component)

1. Beschrijf in eigen woorden wat dit component is, en wat de _core functionaliteit_ is. Gebruik de demo video om een idee te krijgen.
2. Schets het component en de interactie 
3. Laag 1: Onderzoek welke HTML je voor de _core functionaliteit_ nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).
4. Test deze HTML versie op verschillende browsers en devices.
5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en `@supports`.
6. Test deze “enhanced” versie op verschillende browsers en devices.
7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, `@supports` en feature detection.
8. Test deze “enhanced” versie(s) op verschillende browsers en devices.
9. Documenteer je experiment.

#### voor sprint 11
10. In sprint 11 is het doel pleasurable (ga lekker los).
11. Documenteer je experiment.

## 1: Aanpak
Voor de Hallen Amsterdam, moet een formulier komen. Dit wil ik natuurlijk werkend voor iedereen, dus wil ik dit maken d.m.v. `progressive enhancement` en het daarna pleasurable maken. Het formulier is opgedeeld in 3 delen, dit ga ik doen door `<fieldset>` te gebruiken.

## 2: Schets
Ik heb ervoor gekozen om het formulier op te delen in 3 secties (`fieldset`), zodat dit voor de gebruiker overzichtelijker is. Door gebruik te maken van de groene borders en duimpje bij een valid fieldset, zorg ik ervoor dat ik de gebruikerservaring op een positieve manier verbeter.
Boven aan zie je stap 1/3 staan, dit laat aan de gebruiker zien hoeveel er nog komen gaat. Door dit met stappen het te laten zien maak ik gebruik van `Progressive disclosure` om de `User Experience` te verbeteren.
### Schets / ontwerp
![image](https://github.com/TygoWolven/Sprint11-Pleasurable-UI/assets/94455811/71359265-c008-44f9-aedd-b22d1d818028)

## Laag 1: `HTML`
Het werkt in html zie foto hieronder:
<img width="750" alt="image" src="https://github.com/Lmikkers/progressive-enhancement/assets/94455811/b90a38e4-895b-49b7-8e19-54b25d550232">

``` html
<form id="aanmeldForm" method="POST" action="/succes" >

    <fieldset class="visible" id="step1">
        <div>
            <legend>Persoonlijke gegevens</legend>
            <h3 class="smallTitle"><span>Stap 1</span> / 3</h3>
        </div>
        
        <div class="col2">
            <div>
                <label class="req" for="name">Voornaam</label>
                <input type="text" id="name" name="name" minlength="2" required placeholder="Naam"/>
            </div>
            
            <div>
                <label class="req" for="surname">Achternaam</label>
                <input type="text" id="surname" name="surname" minlength="2" required placeholder="Achternaam"/>
            </div>
        </div>
        

        <label class="req" for="email">E-mail</label>
        <input type="email" name="email" id="email" placeholder="naam@email.com" required>

        <label class="req" for="vraagAanbod">Vraag of aanbod?</label>

            <div>
                <input type="radio" id="vraag" name="vraagAanbod" value="Vraag">
                <label for="vraag">Vraag</label>
            </div>
            
            <div>
                <input type="radio" id="aanbod" name="vraagAanbod" value="Aanbod">
                <label for="aanbod">Aanbod</label>
            </div>
        

        <label class="req" for="buurt-select">In welke buurt woont u?:</label>
        <div class="col2">
            <select name="buurt" id="buurt-select" required>
                <option value="">--Kies een buurt--</option>
                <option value="bos-en-lommer">Bos en Lommer</option>
                <option value="westerpark">Westerpark</option>
                <option value="de-baarsjes">De Baarsjes</option>
                <option value="oud-west">Oud West</option>
                <option value="nieuw-west">Nieuw West</option>
            </select>
        </div>
    </fieldset>

    <fieldset id="step2">
        <div>
            <legend>Initiatief informatie</legend>
            <h3 class="smallTitle"><span>Stap 2</span> / 3</h3>
        </div>

        <label class="req" for="name">
            Titel initiatief
        </label>
        <input type="text" name="titel" placeholder="Titel initiatief" minlength="2" required>

        <label class="req" for="description">
            Beschrijf uw initiatief
        </label>
        <textarea name="description" id="description" cols="30" rows="10" minlength="5" placeholder="Beschrijf uw initiatief" required></textarea>

        <label for="category">Kies uw categoriën:</label>
        <div>
            <label for="tuin"><input type="checkbox" name="category" id="tuin" value="Tuin"><span>Tuin</span></label>
            <label for="feest"><input type="checkbox" name="category" id="feest" value="Feest"><span>Feest</span></label>
            <label for="voertuig">
                <input type="checkbox" name="category" id="voertuig" value="Voertuig">
                <span>Voertuig</span>
            </label>
            <label for="hulp"><input type="checkbox" name="category" id="hulp" value="Hulp"><span>Hulp</span></label>
            <label for="buiten"><input type="checkbox" name="category" id="buiten" value="Buiten"><span>Buiten</span></label>
            <label for="binnen"><input type="checkbox" name="category" id="binnen" value="Binnen"><span>Binnen</span></label>
        </div>
        <label for="image">Upload afbeelding</label>
        <input type="file" id="image" name="image" accept="image/png, image/jpeg" />
    </fieldset>
        
    <fieldset id="step3">
        <div>
            <legend>Locatie en tijd</legend>
            <h3 class="smallTitle"><span>Stap 3 / 3</span></h3>
        </div>
        <div class="col2">
            <div>
                <label class="req" for="start">Start datum:</label>
                <input type="date" id="startDate" name="trip-start" required min="20-05-2024"/>
            </div>   
            <div>
                <label class="req" for="end">Eind datum:</label>
                <input type="date" id="endDate" name="trip-end" required min="20-05-2024"/>
            </div>   
        </div>
        <div class="col2">
            <div>
                <label class="req" for="startTime">Start tijd</label>
                <input type="time" name="startTime" required min="07:00" max="24:00">
            </div>
            <div>
                <label class="req" for="endTime">Eind tijd</label>
                <input type="time" name="endTime" required min="07:00" max="24:00">
            </div>
        </div>
    </fieldset>
</form>

```

## Laag 2: `CSS`
Ik ben daarna gaan kijken wat voor `css` ik wil toevoegen, de huisstijl en verdeling van de tabellen. Zie hieronder hoe ik dit gedaan heb

Ook heb ik de `html` wat aangepast, met classen, ook classes die al bestonden in mijn project.

> Updated `HTML` met classes:

``` html
<form id="aanmeldForm" method="POST" action="/succes" >

    <fieldset class="visible" id="step1">
        <div>
            <legend>Persoonlijke gegevens</legend>
            <h3 class="smallTitle"><span>Stap 1</span> / 3</h3>
        </div>
        
        <div class="col2">
            <div>
                <label class="req" for="name">Voornaam</label>
                <input type="text" id="name" name="name" minlength="2" required placeholder="Naam"/>
            </div>
            
            <div>
                <label class="req" for="surname">Achternaam</label>
                <input type="text" id="surname" name="surname" minlength="2" required placeholder="Achternaam"/>
            </div>
        </div>
        
        <label class="req" for="email">E-mail</label>
        <input type="email" name="email" id="email" placeholder="naam@email.com" required>

        <label class="req" for="vraagAanbod">Vraag of aanbod?</label>

            <div>
                <input type="radio" id="vraag" name="vraagAanbod" value="Vraag">
                <label for="vraag">Vraag</label>
            </div>
            
            <div>
                <input type="radio" id="aanbod" name="vraagAanbod" value="Aanbod">
                <label for="aanbod">Aanbod</label>
            </div>
        

        <label class="req" for="buurt-select">In welke buurt woont u?:</label>
        <div class="col2">
            <select name="buurt" id="buurt-select" required>
                <option value="">--Kies een buurt--</option>
                <option value="bos-en-lommer">Bos en Lommer</option>
                <option value="westerpark">Westerpark</option>
                <option value="de-baarsjes">De Baarsjes</option>
                <option value="oud-west">Oud West</option>
                <option value="nieuw-west">Nieuw West</option>
            </select>
        </div>

    </fieldset>

    <fieldset id="step2">
        <div>
            <legend>Initiatief informatie</legend>
            <h3 class="smallTitle"><span>Stap 2</span> / 3</h3>
        </div>

        <label class="req" for="name">
            Titel initiatief
        </label>
        <input type="text" name="titel" placeholder="Titel initiatief" minlength="2" required>

        <label class="req" for="description">
            Beschrijf uw initiatief
        </label>
        <textarea name="description" id="description" cols="30" rows="10" minlength="5" placeholder="Beschrijf uw initiatief" required></textarea>

        <label for="category">Kies uw categoriën:</label>
        <div>
            <label for="tuin"><input type="checkbox" name="category" id="tuin" value="Tuin"><span>Tuin</span></label>
            <label for="feest"><input type="checkbox" name="category" id="feest" value="Feest"><span>Feest</span></label>
            <label for="voertuig">
                <input type="checkbox" name="category" id="voertuig" value="Voertuig">
                <span>Voertuig</span>
            </label>
            <label for="hulp"><input type="checkbox" name="category" id="hulp" value="Hulp"><span>Hulp</span></label>
            <label for="buiten"><input type="checkbox" name="category" id="buiten" value="Buiten"><span>Buiten</span></label>
            <label for="binnen"><input type="checkbox" name="category" id="binnen" value="Binnen"><span>Binnen</span></label>
        </div>
        
        <label for="image">Upload afbeelding</label>
        <input type="file" id="image" name="image" accept="image/png, image/jpeg" />
        
    </fieldset>
       

    <fieldset id="step3">
        <div>
            <legend>Locatie en tijd</legend>
            <h3 class="smallTitle"><span>Stap 3 / 3</span></h3>
        </div>

        <div class="col2">
            <div>
                <label class="req" for="start">Start datum:</label>
                <input type="date" id="startDate" name="trip-start" required min="20-05-2024"/>
            </div>   
            <div>
                <label class="req" for="end">Eind datum:</label>
                <input type="date" id="endDate" name="trip-end" required min="20-05-2024"/>
            </div>   
        </div>
        

        <div class="col2">
            <div>
                <label class="req" for="startTime">Start tijd</label>
                <input type="time" name="startTime" required min="07:00" max="24:00">
            </div>
            <div>
                <label class="req" for="endTime">Eind tijd</label>
                <input type="time" name="endTime" required min="07:00" max="24:00">
            </div>
        </div>

    </fieldset>

</form>

```


``` css
/* Form Colors */
:root {
    --validColor: #43dd93;
    --invalidColor: #e25f41;
}

/* FORMULIER PAGINA */
/* op display none voor de formulier steps */
fieldset {
    position: relative;
    display: none;
    flex-direction: column;
    border: none;
    font-size: 1em;
    padding: 1rem 0;
}
/* wanneer class visible krijgt > veranderd de display naar flex */
fieldset.visible {
    display: flex;
}
fieldset:valid::before {
    /* content: "✅"; */
    content: "👍";
    position: absolute;
    top: 2rem;
    right: 0;
    font-size: 3rem;
}
fieldset:valid legend {
    color: var(--validColor);
}  
#aanmeldForm input:required:valid,
#aanmeldForm textarea:valid,
#aanmeldForm select:valid {
    border: 2px solid var(--validColor);
}
form button.btnNext,
form button.btnBack  {
    align-self: flex-end;
    width: max-content;
}
fieldset:valid button.btnNext {
    background-color: var(--validColor);
    transition: .25s;
}
fieldset:valid button.btnNext:hover {
   scale: 1.05;
}
fieldset:valid .smallTitle span {
    font-weight: 400;
    color: var(--validColor);
}
fieldset:valid button {
    background: var(--validColor)
}
.containerButtons {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
}
/* END FORMULIER  */
```

