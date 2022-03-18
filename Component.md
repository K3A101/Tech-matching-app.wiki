# Component

## Inhoudsopgave
- [Progressive enhancement](https://github.com/K3A101/Tech-matching-app/wiki/Component#progressive-enhancement)
- [Feature](https://github.com/K3A101/Tech-matching-app/wiki/Component#concept)
- [Web Api's](https://github.com/K3A101/Tech-matching-app/wiki/Component#web-apis)
- [HTML](https://github.com/K3A101/Tech-matching-app/wiki/Component#html-paginas)
- [CSS](https://github.com/K3A101/Tech-matching-app/wiki/Component#css)
- [Javascript](https://github.com/K3A101/Tech-matching-app/wiki/Component#javascript)
- [Formulier validatie enhancement](https://github.com/K3A101/Tech-matching-app/wiki/Component#form-validatie-enhancement)

---

## **Progressive enhancement**

> The word progressive in progressive enhancement means creating a design that achieves a simpler-but-still-usable experience for users of older browsers and devices with limited capabilities, while at the same time being a design that progresses the user experience up to a more-compelling, fully-featured experience for users of newer browsers and devices with richer capabilities.
**- Mozilla MDN**
De opdracht houd in dat ik verschillende websites bezoeken en deze bestuderen, of ze gebruik maken van progressive enhancement. 


#### Wat is progressive enhancement ?
Progessive enhacements zorgt ervoor dat de gebruikerservaring worden verhoogd. Door gebruikt te maken van client side javascript.Dus websites moet kunnen werken zonder javascript in oudere browsers. In nieuwere browsers kun je compontenten verhogen door met javascript om de gebruikers ervaring beter te maken.

### Voorbeelden:
Ik heb daarvoor twee voorbeelden gevonden. Deze zijn Youtube en Brightspace (DLO)
#### **Youtube**


![Youtube](https://github.com/K3A101/Tech-matching-app/blob/main/assets/youtube-hover.png)

De enhancements is te zien in de homepagina van youtube.Daarop kun je de thumbnails van de videos, hoveren. De thumbanils wordt vergroot en er komt meer details erbij. Er word de property `transform: scale()` en de selector gebruikt. Wat nog gebeurt krijg je ook een gespeelde preview van de video. Zonder javascript werkt youtube prima.


#### **DLO Brightspace**


![DLO](https://github.com/K3A101/Tech-matching-app/blob/main/assets/dlo-brightspace.png)

Een andere voorbeeld die ik had gezocht is dlo. Het is informatie bronnen van school gelerateerde zaken. Een enhancement die er wordt gebruikt, is dat alle vakken visueel te zien zijn als thumbnails. Ik heb javascript uitgeschakeld en DLO werk helemaal niet, ik zag alleen maar een witte scherm. Dus DLO is afhankelijk van Javascript om te werken. 

---

## Concept
Mijn concept is een matching applicatie voor zelf geleerde kunstenaars die op zoek zijn naar inspiratie om jurken te tekenen. Op basis van de ingevoerde voorkeuren in een formulier krijg de gebruiker verschillende matches of resultaten te zien. 

## Feature - Zoekopdracht
Voor de individuele opdracht moet ik een feature gaan bedenken voor de matching applicatie. De feature is gebaseerd op een [job story](https://github.com/K3A101/Tech-matching-app/wiki/Requirements-lijst) en [enkele eisen](https://github.com/K3A101/Tech-matching-app/wiki/Requirements-lijst).

De feature die ik wilde uitwerken is het krijgen van resultaten wanneer de gebruiker in het formulier iets vult. De data wordt gefilterd op basis van wat de gebruik had gekozen.

---

### Feature voor **Client Side**
Voor de client side ga ik API's gebruiken die ervoor zorgt voor progressive enhancements. Ik heb gedurende de process verschillende APi's geprobeerd maar, ik veranderde idee of de API's werkten helemaal niet. Dus uiteindelijk kwam ik met een idee om iets te doen met het formulier want in mijn applicatie heb ik er twee. Omdat het een process is, ga ik alles documenteren.

### Idee 1
![Homepagina](https://github.com/K3A101/Tech-matching-app/blob/main/assets/matches.png)
Voor mijn eerste idee wilde enhancement toepassen op de matches zelf.
Wanneer de gebruiker een match heeft gevonden en opgeslagen in hun profiel kunnen ze de **afbeeldingen aanpassen** voor het tekenen. Bijvoorbeeld kleurpallette kopiëren  uit de afbeelding en de afbeelding vergroten. Verder wilde ik de matches opmaken in een carroussel lay-out, maar ik ben verder gegaan met de kaart ontwerp methode
 


**Prograssive enhancements** voor de matches:
- Met knoppen/toets door de carrousel klikken/drukken
- de afeelding vergroten
- kleurpalette kopiëren
- details van de afbeelding weghalen.

**API's** die ik zou gebruiken zijn:
- Clipboard API
- Fullscreen API
- Eyedropper API
- Color Thief API


## Web API's


### Clipboard API
Met dit API kun je elementen op de browser kopïeren. Om tekst naar de clipboard te kopieren moet je de methode `writeText()` gebruiken. Je hebt ook de copy event. Wanneer de gebruiker iets wil kopïeren. Met dit Web API was het mogelijk om de kleurcodes van de kleurpallette te kopieren.  

Voorbeeld van copy event op MDN:
```javascript
const source = document.querySelector('div.source');

source.addEventListener('copy', (event) => {
    const selection = document.getSelection();
    event.clipboardData.setData('text/plain', selection.toString().toUpperCase());
    event.preventDefault();
});

```


### Fullscreen API
Met de fullscreen api kun je methode plaatsen aan een element. Dit zorg ervoor dat de element in fullscreen gaat en weer uit gaat wanneer het niet nodig is. Dus er wordt de hele scherm gebruikt. De user interface gaat weg en de enige focus wordt de lement met de API. Ik wil dit gebruiken om **de afbeeling van de match te vergroten**.

#### Methoden te gebruiken bij de Fullscreen API
- `document.exitFullscreen()`, Een verzoek om uit de fullscreen mode te gaan.

- `element.requestFullscreen()`, Om een gekozen element in fullscreen te plaatsen

### Eyedropper API
Met de eyedropper API kunnen gebruikers **kleuren uit de scherm halen**. Hiermee kan de gebruiker een kleurpallette aanmaken voor inspiratie. Een nadeel van dit API is dat het weinig ondersteund is. Het werkt alleen in Chrome, Edge en Opera. Dus het is best wel eperimenteel.

IK zag hier een voorbeeld op github hoe je Eyedropper kan gebruiken.
```javascript
// Eyedropper object maken
let eyeDropper = new EyeDropper();

// Eyedropper te activeren
let icon = document.getElementById("eyeDropperIcon")
icon.addEventListener('click', e => {
    eyeDropper.open()
    .then(colorSelectionResult => {
        // return hex kleurcode (#RRGGBB) van de geselecteerde pixel
        console.log(colorSelectionResult.sRGBHex);
    })
    .catch(error => {
        // handle the user choosing to exit eyedropper mode without a selection
    });
})

```
Ik heb een beetje geprobeerd, het is me wel gelukt om eydropper actief te maken, maar ik moets een output maken zodat ik de kleurcodes kan zien. Maar het is mij niet gelukt om dat te doen. In de eerdere versies heb ik geprobeerd om de API te implementeren maar, soms werkt het, soms niet. 

```javascript
const button = document.querySelector('#eyedropperButton');

if ('EyeDropper' in window) {
    const eyeDropper = new EyeDropper();

    button.addEventListener('click', () => {
        eyeDropper
            .open()
            .then(colorSelectionResult => {
                document.body.style.backgroundColor = colorSelectionResult.sRGBHex;
            })
            .catch(() => {
                // The user canceled selection
            });
    });
} else {
    // The EyeDropper API isn't supported
}
```


### Color thief API
Color thief is een third-party Api, waarvan je een kleurpallette uit een afbeelding kan uithalen.  In deze Api [documentatie](https://lokeshdhakar.com/projects/color-thief/) waren er verschillende manieren hoe je het kon implementeren. 

#### Manieren om de Api toe te voegen:
- In node.js
- Via de browser 
- Of Client side javascript

Ik heb gekozen om api toe te voegen in de server en de client. Er was een defect in de package, en kon niet verder installeren. De foutmelding was, de package is een oudere versie van NPM gemmaakt. Maar ik geef toch  de stappen weer. 

### API gebruiken:
1. `npm i --save colorthief`: installeren als een depedency met npm
1. `<script src="https://cdnjs.cloudflare.com/ajax/libs/color-thief/2.3.0/color-thief.umd.js"></script>`: zet de script link in de template engine.
1.Importeren en gebruiken in client-side javascript als een   ES6 module:

```html
<!-- index.ejs -->
<script type="module" src="app.js"></script>
```
```javascript
// script.js
import ColorThief from './node_modules/colorthief/dist/color-thief.mjs'

const colorThief = new ColorThief();
const img = document.querySelector('img');

if (img.complete) {
  colorThief.getColor(img);
} else {
  image.addEventListener('load', function() {
    colorThief.getColor(img);
  });
}
// Bron: https://lokeshdhakar.com/projects/color-thief/
```

---
# Html pagina's 
Het was de tijd om mijn wireframe om te zetten, naar html paginas. Voor backend heb ik gebruikt gemaakt van template engine om de html via de server te sturen naar de client. Ik heb niet precies dezelfde huistijl gebruikt van de wireframe dus er is een kleine verschil. Ook is de layout anders. 

Om het makkelijk voor mezelf te maken heb ik alles op een normale html en css bestand samengesteld en dan gekopieerd in de ejs template engine. Meer over ejs template engine [lees hier](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine). Ik heb drie pagina's gemaakt  uit de wireflow die noodzakelijk zijn voor de functionaliteit. Voor de functionaliteit is er een **formulier pagina** nodig waar de gebruiker voorkeuren kan kiezen. Een **homepagina** waar de resultaten getoond worden. En een **gebruikers profielpagina** met de opgeslagen matches van de gebruiker.

**Toevoeging**: <br>
Als toevoeging heb ik een nieuwe formulier pagina gemaakt, waar gebruikers zelf matches in de applicatie kan toevoegen. 

![Matches toevoegen](https://github.com/K3A101/Tech-matching-app/blob/main/assets/toevoegen-formulier.png)

### Formulier pagina
Dit is de formulierpagina waar de gebruiker voorkeur voor de jurk kan kiezen. Hier kan de gebruiker op basis van kleur en type filtreren. Dus als de gebruiker de 'gebruik voorkeur'  knop klikt, dan krijg de gebruiker aantal resultaten op basis van wat ze in de formulier had gekozen. Voor nu kan je niks zien omdat er is geen maches vinden. Ik wil nog een bericht geven van er is geen matches gevonden.

![Formulier](https://github.com/K3A101/Tech-matching-app/blob/main/assets/homepagina-matching-applicatie.png)

### Home pagina / Resultaten pagina 

Bij de resultaten pagina heb ik matches opgemaakt als  thumbnails. Je kan de afbeelding in de profielpagina opslaan, verwijderen en downloaden. Daar ligt mijn focus niet, het gewoon als decoratie. Onderaan staat de maker van deze match, de publicatiedatum en de beschrijving van de afbeelding. Voor deze informatie had ik een ander formulier nodig. Uiteindelijk kun je kleur uit de afbeelding halen. Ik heb hiervoor de `input [type ="color"]`gebruikt. Maar ik heb ook de eyedropper web api gebruikt, het ook hetzelfde maar er is geen output, die moet nog   verder uitwerken. 

![Homepagina](https://github.com/K3A101/Tech-matching-app/blob/main/assets/matches.png)

### Profiel pagina

Het Profielpagina heeft geen waarde voor mijn functionaliteit. Volgens mij wireframe kan de gebruiker zich inloggen en matches opslaan. In je profiel staat alleen de foto van de afbeelding, maar om de details te zien moet u op de foto klikken. Ik heb de detailpagina van de repository verwijdert.
![Gebruikers profiel pagina](https://github.com/K3A101/Tech-matching-app/blob/main/assets/profiel-pagina.png)


---

# CSS

## CSS structuur
Voor elk ejs heb ik een stylesheet gemaakt. Het is niet goeie praktijk, maar voor mij is makkelijker om html te stijlen. Om het structuur duidelijker te maken heb ik een schema gemaakt.

![HTML/CSS structuur](https://github.com/K3A101/Tech-matching-app/blob/main/assets/html-css-structuur.jpg)


Voor de stijling had ik een css bestand voor alle pagina's. Voor de header, footer, lettertype en kleurpalletten. 

```css
/* STYLE.CSS */


/********************/
/* Algemene stijlen */
/********************/

/* Kleur pallette voor de applicatie */
:root {
    --heading-kleur: #605AD5;
    --heading-tekst: 'colendra', 'lato', sans-serif;

    --achtergrond-kleur-1: #8FA6E9;
    --achtergrond-kleur-2: #f2f1ff;
    --achtergrond-kleur-3: #FFFFFF;

    --links-kleur: #462A78;
    --actief-link: #8d52f1;

    --bodytekst-kleur: #414141;
    --bodytekst: 'brandon grotesque', 'lato', sans-serif;
    --links-tekst: #ffffff;

}
```
Verder heb ik per pagina een eigen css bestand gemaakt, om speciefiek stijling toe te passen. Voor nu dit manier te doen omdat het waren alleen maar drie pagina's. Maar voor de volgende keer ga ik aan de slag met een build tool. Want ik had niet de tijd om een build tool toe in te zetten. En ik vermijd om classes te gebruiken (soms moet gewoon).


---

# Javascript 
Ik heb binnen dit applicatie twee client-side javascript bestanden. Hieronder ziet u een voorbeeld van hoe het structuur in elkaar zit. 

![Javscript bestanden](https://github.com/K3A101/Tech-matching-app/blob/main/assets/javascript.jpg)

## Wat ik heb gedaan met:
1. Navigatie menu zichtbaar maken met een hambergurmenu afbeelding.
1. Formulier valideren met een Form validation web API.


### Navigatie menu
Als je op de hamburgermenu klikt, komt de naviagtie menu naar voren. Hieronder kun u de code zien  die ik heb gebruikt. 

![Navigatie menu](https://github.com/K3A101/Tech-matching-app/blob/main/assets/navigatiemenu.png)

```javascript
// Dom manipulatie
const navigatieMenu = document.querySelector("header nav ul");
const hamburgerMenu = document.querySelector(".menu");
const images = document.querySelector(".images");

console.log(images);
console.log(navigatieMenu, hamburgerMenu);

// Functie om de hamburger menu een class="toon-menu" te geven
function zichtbaarMaken() {
    navigatieMenu.classList.toggle("toon-menu");
}

// Een click event om de functie te laten uitvoeren.
hamburgerMenu.addEventListener("click", zichtbaarMaken);
```

# Form validatie (enhancement)
Uiteindelijk heb ik Formulier validatie API als progressive enhancement gebruikt. Dus gebruiker krijgt een afbeelding wanneer ze de formulier proberen te indienen zonder in te vullen. Ook krijg de gebruiker een bericht wanneer die niet de aantal karakters heeft voldoen. 

Zonder javascript kan de form validatie terugvallen met HTML en CSS onder de `:invalid`, `:valid` en `:required` psuedo classess in css. 

### Formulier indienen zonder iets te zetten
![Niks invullen](https://github.com/K3A101/Tech-matching-app/blob/main/assets/niks-invullen.png)


### Aantal karakters 
![Aantal karakters](https://github.com/K3A101/Tech-matching-app/blob/main/assets/aantal-karakters.png)


### De code
Hier is de code die ik heb gebruikt voor de formulier validatie. Ik heb het gehaald uit [MDN Web docs](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation).

```javascript

// Als je nikst in de tekst invoervelden krijg je verschillende meldingen. 
const form = document.getElementsByTagName('form')[0];
const interesseNaam = document.getElementById('interesse');
const naamError = document.querySelector('#interesse + span.error');

interesseNaam.addEventListener('input', function (event) {
        if (interesseNaam.validity.valid) {
        naamError.textContent = ''; 
        naamError.className = 'error';
    } else {
        showError();
    }
});
// Elke keer dat de gebruiker iets invoert,
// wordt in de achtergrond gewerkt of de data geldig zijn. 
form.addEventListener('submit', function (event) {
    if (!interesseNaam.validity.valid) {
        showError();
        event.preventDefault();
    }
});

function showError() {
    if (interesseNaam.validity.valueMissing) {
        naamError.textContent = 'Je moet een interesse naam invullen.';
    } else if (interesseNaam.validity.badInput) {
        naamError.textContent = 'Naam moet alleen een text zijn.';
    } else if (interesseNaam.validity.tooShort) {
        naamError.textContent = `Interesse naam moet tenminste ${ interesseNaam.minLength } karakters hebben; Je hebt ${ interesseNaam.value.length } ingevoerd.`;
    }
    naamError.className = 'error active';
}

console.log(interesseNaam, naamError);

```

Bronnen:
- [MDN Mozilla Web API's](https://developer.mozilla.org/en-US/docs/Web/API)
- [Unblocking clipboard access](https://web.dev/async-clipboard/)
- [Eyedropper Api repository](https://github.com/WICG/eyedropper-api)
- [Color Thief](https://lokeshdhakar.com/projects/color-thief/)