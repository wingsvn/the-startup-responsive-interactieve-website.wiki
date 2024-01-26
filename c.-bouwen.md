Vanuit mijn breakdownschets heb ik een opzet gemaakt in html. Deze bestaat uit een header, een main met secties en een footer. Daarna heb ik met css een statische website gemaakt van mijn ontwerp.

In de root heb ik de basis kleuren toegevoegd die ik voor de website ga gebruiken. 
```css
:root {
    --body-color: #fff;
    --blue-accent: #003cfb;
    --green-accent: #02c758; 
    --grey-color: #f2f2f2;
    --text-color: #000;
}
```

Daarna heb ik de website per onderdeel in css vorm gegeven. De header heb ik een fixed positie gegeven, de elementen binnen de header heb ik gepositioneerd met flexbox. 

De main heb ik ingedeeld in 2 secties. De 1e sectie bestaat uit 2 div's. Door de sectie positie relative te geven, kan ik met positie absolute de kinderen van deze sectie apart positioneren.
```css
section.project {
    position:relative;

div.background {
    position: absolute;
```
De 2e sectie bestaat uit een ul met list items (de fases van het proces).

In de footer heb ik met justify-content en align-items de mascotte van Van Ons gepositioneerd in het midden.

Verder heb ik met @font-face de fonts van Van Ons geïmporteerd naar css. Hiervoor heb ik de font eerst zelf een naam gegeven en vervolgens het bestand geimporteerd.
```css
@font-face {
    font-family: MarkProRegular;
    src: url(./Fonts/MarkProRegular.otf)
}
```

Voor de navigatie heb ik een aparte sectie gecodeerd met de linkjes naar andere pagina's en deze een negatieve margin gegeven, zodat deze uit beeld valt. 
```css
nav.nav-menu {
    display: flex;
    justify-content: center;
    width:100vw; 
    height: 100vh;
    border-bottom-left-radius: 2rem;
    background-color: var(--blue-accent);
    margin-top: -42rem; /* om de nav te verbergen  */
 }
```

Ik heb breakpoints toegevoegd voor een groter beeldscherm dmv @media. Door de list items een display: inline-flex te geven zorg ik ervoor dat de content als kolommen naast elkaar staan.

``` css
    li.phase {
        display: inline-flex; /* om de items in kolommen naast elkaar te zetten */
    }
```

# javascript
Met de js 3-stappenplan zorg ik voor de interactie van het menu. 
``` js
//hiermee selecteer ik het elementen waar na een interactie moet plaatsvinden
const hamburger = document.querySelector('.hamburger');
//console.log("hamburger")

const nav = document.querySelector('.nav-menu');
//console.log("nav")

//hier voeg ik een event toe aan een element en koppel ik de actie die moet plaatsvinden
hamburger.addEventListener('click', function(){
console.log("click")

    nav.classList.toggle('active') // hiermee komt de navigatie-links te voorschijn
});
```

# conventies
* 2x tab inspring voor 
* 1 regel white space tussen secties voor ademruimte
* alt tekst toevoegen bij afbeeldingen





