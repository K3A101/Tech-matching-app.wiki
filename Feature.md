## Inhoudsopgave
- [Concept](https://github.com/K3A101/Tech-matching-app/wiki/Feature#concept)
- [Feature](https://github.com/K3A101/Tech-matching-app/wiki/Feature#feature---zoekopdracht)
- [Feature voor Server Side](https://github.com/K3A101/Tech-matching-app/wiki/Feature#feature-voor-server-side)
- [Feature voor client Side](https://github.com/K3A101/Tech-matching-app/wiki/Feature#feature-voor-client-side)
- [Web Api's](https://github.com/K3A101/Tech-matching-app/wiki/Feature#web-apis)


---

## Concept
Dit is een matching applicatie voor zelf geleerde kunstenaars die op zoek zijn naar inspiratie om jurken te tekenen. Op basis van de ingevoerde voorkeuren in een formulier krijg de gebruiker verschillende matches of resultaten. 

## Feature - Zoekopdracht
Voor de individuele opdracht moet ik een feature gaan bedenken voor de matching applicatie. De feature is gebaseerd op een [job story](https://github.com/K3A101/Tech-matching-app/wiki/Requirements-lijst) en [enkele eisen](https://github.com/K3A101/Tech-matching-app/wiki/Requirements-lijst).

De feature die ik wilde uitwerken is het krijgen van resultaten wanneer de gebruiker in het formulier iets vult. De data wordt gefilterd op basis van wat de gebruik had gekozen.

--- 


### Feature voor Server Side 
In de server side ga ik data van de matches opslaan in een database opslaan in een database. 

De gebruikers moet een formulier invullen met de voorkeuren voor de jurk. En krijgt verschillende resultaten te zien met afbeeldingen en beschrijvingen. De matches zijn gefilteerd op basis van de gebruiker's voorkeur. Er word data verzameld van de  opgeslagen resultaten zoals jpg/png bestand, maker van de afbeelding, een id, kleur, de stijl ect. Verder wordt de data opgeslagen in de database. Wanneer de gebruiker weer op de applicatie komt, krijgt die zijn eerder gezochte vooerkeuren te zien.

```javascript
// Soort data die opgeslagen gaat worden in de database

 {
        "id": 12,
        "slug": "dress-6",
        "url": "dress-2.png",
        "kleur": "paars",
        "typeJurk": "zomerjurk",
        "gebruikersnaam": "Belle",
        "publicatiedatum": "22-10-2021",
        "beschrijving": "T'Challa, heir to the hidden but advanced kingdom of Wakanda, must step forward to lead his people into a new future and must confront a challenger from his country's past."
    }

```
Om meer over de database structuur te lezen moet u naar de [database pagina](https://github.com/K3A101/Tech-matching-app/wiki/Database) gaan.

---
### Feature voor **Client Side**
Voor de client side ga ik API's gebruiken die 
Wanneer de gebruiker een match heeft gevonden en opgeslagen in hun profiel kunnen ze de **afbeeldingen aanpassen** voor het tekenen. Bijvoorbeeld kleurpallette kopiëren  uit de afbeelding en de afbeelding vergroten. Verder de layout wordt omgezet als een  **carrousel** waarmee gebruikers door de matches kan swipen.


**Prograssive enhancements** voor de carrousel:
- Met knoppen/toets door de carrousel klikken/drukken
- de afeelding vergroten
- kleurpalette kopiëren
- details van de afbeelding weghalen.

**Web API's** die ik zou gebruiken zijn:
- Clipboard API
- Fullscreen API
- Eyedropper tool
- Color Thief API



## Web API's


### Clipboard API
Met dit API kun je elementen op de browser kopïeren. Om tekst naar de clipboard te kopieren moet je de methode `writeText()` gebruiken. Je hebt ook de copy event. Wanneer de gebruiker iets wil kopïeren. Ik wil doormiddel van een knop of short cuts iets de kleurpallet kopïeren. 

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
// Create an EyeDropper object
let eyeDropper = new EyeDropper();

// Enter eyedropper mode
let icon = document.getElementById("eyeDropperIcon")
icon.addEventListener('click', e => {
    eyeDropper.open()
    .then(colorSelectionResult => {
        // returns hex color value (#RRGGBB) of the selected pixel
        console.log(colorSelectionResult.sRGBHex);
    })
    .catch(error => {
        // handle the user choosing to exit eyedropper mode without a selection
    });
})
```
### Color thief API
Met deze APi kun je een kleurpallette uit een afbeelding halen. In de documentatie waren er verschillende manieren hoe je het kon implementeren. Ik heb gebruikt gemaakt van de color thief documentatie. Jammer genoeg kon ik niet verder met dit API, omdat de packages defect zijn. 



Bronnen:
- [MDN Mozilla Web API's](https://developer.mozilla.org/en-US/docs/Web/API)
- [Unblocking clipboard access](https://web.dev/async-clipboard/)
- [eyedropper Api repository](https://github.com/WICG/eyedropper-api)