# Javascript onderwerpen

### Inhoudsopgave
- [Progressive enhancements](https://github.com/K3A101/Tech-matching-app/wiki/_new#progressive-enhancement)
- [ Web API's](https://github.com/K3A101/Tech-matching-app/wiki/_new#web-apis)
- [Events]()

---

## **Progressive enhancement**

> The word progressive in progressive enhancement means creating a design that achieves a simpler-but-still-usable experience for users of older browsers and devices with limited capabilities, while at the same time being a design that progresses the user experience up to a more-compelling, fully-featured experience for users of newer browsers and devices with richer capabilities.
**- Mozilla MDN**

Voor front-end heb ik verschillende opdrachten gemaakt, waar ik naar verschillende website ging om te kijken waar progressive enhancement werd toegepast.

#### Wat is progressive enhancement ?
Progessive enhacements zorgt ervoor dat de gebruikerservaring worden verhoogd. Door gebruikt te maken van client side javascript.Dus websites moet kunnen werken zonder javascript in oudere browsers. In nieuwere browsers kun je compontenten verhogen door met javascript om de gebruikers ervaring beter te maken.

### Voorbeelden:

#### **Youtube**


![Youtube](https://github.com/K3A101/Tech-matching-app/blob/main/assets/youtube-hover.png)

Ik heb de voorbeeld van youtube gebruikt. Een voorbeeld van enhancement. In de homepagina van youtube kun je op de thumbnails van de videos, hoveren. De thumbanils wordt vergroot en er komt meer details erbij. Er word de property `transform: scale()` en de selector gebruikt. Wat nog gebeurt krijg je ook een gespeelde preview van de video. Zonder javascript werkt youtube prima.


#### **DLO Brightspace**


![DLO](https://github.com/K3A101/Tech-matching-app/blob/main/assets/dlo-brightspace.png)

Een andere voorbeeld die ik had gezocht is dlo. Het is een informatie bron voor de vakken. Een enhancement die er wordt gebruikt, is dat alle vakken visueel te zien zijn als thumbnails. Ik heb javascript uitgeschakeld en DLO werk helemaal niet, ik zag alleen maar een witte scherm. Dus DLO is afhankelijk van Javascript om te werken. 

---

## Web API's
Ik heb een paar API onderzocht die ik zal gebruiken in mijn feature. Om mijn concept te bekijken ga u naar deze [link]() toe.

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

