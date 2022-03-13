# Elke week gedaan
- [Week 1](https://github.com/K3A101/Tech-matching-app/wiki/Logboek#week-1)
- [Week 2](https://github.com/K3A101/Tech-matching-app/wiki/Logboek#week-2)
- [Week 3](https://github.com/K3A101/Tech-matching-app/wiki/Logboek#week-3)
- [Week 4](https://github.com/K3A101/Tech-matching-app/wiki/Logboek#week-4)

---

## Week 1 

### Project Tech

- Een concept bedenken en onderzoeken naar de doelgroep
- Vijf job stories gemaakt.
- Requirement lijst gemaakt.
- Wireframe gemaakt.
- Repository gemaakt voor het project
- Met de  terminal gewerkt.
- Theorie gelezen over het bovengenoemde punten.

### Back-end 

- Npm geinstalleerd
- packages gedownload 
- Packages zoeken voor de feature.
- server aangemaakt en dan dingen toevoegen
- Packages runnen met node.js

#### Boilerplate installeren
- Installeren npm via terminal
- installeren node

```shell
 npm init 
#   of
npm init --yes
# Dit is de standard package.json structuur

  "name": "my_package",
  "description": "",
  "version": "1.0.0",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/monatheoctocat/my_package.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/monatheoctocat/my_package/issues"
  },
  "homepage": "https://github.com/monatheoctocat/my_package"
}

```
- packages installeren

`npm install <package naam>`

- Packages verwijderen

`npm uninstall <package naam>`




### Front-end 

- Theorie gelezen over javasript.
- Javascript geoefend met freecodecamp.
- Bedenken over progressive enhancement voor de feature. 

### **Progerssive enhancement voor feature**

> The word progressive in progressive enhancement means creating a design that achieves a simpler-but-still-usable experience for users of older browsers and devices with limited capabilities, while at the same time being a design that progresses the user experience up to a more-compelling, fully-featured experience for users of newer browsers and devices with richer capabilities.
**- Mozilla MDN**

Voor front-end heb ik verschillende opdrachten gemaakt, waar ik naar verschillende website ging om te kijken waar progressive enhancement werd toegepast.

#### Wat is progressive enhancement ?
Progessive enhacements zorgt ervoor dat de gebruikerservaring worden verhoogd. Door gebruikt te maken van client side javascript.Dus websites moet kunnen werken zonder javascript in oudere browsers. In nieuwere browsers kun je compontenten verhogen door met javascript om de gebruikers ervaring beter te maken.

### Voorbeelden:

#### **Youtube**


![Youtube](https://github.com/K3A101/Tech-matching-app/blob/main/assets/dlo-brightspace.png)

Ik heb de voorbeeld van youtube gebruikt. Een voorbeeld van enhancement. In de homepagina van youtube kun je op de thumbnails van de videos, hoveren. De thumbanils wordt vergroot en er komt meer details erbij. Er word de property `transform: scale()` en de selector gebruikt. Wat nog gebeurt krijg je ook een gespeelde preview van de video. Zonder javascript werkt youtube prima.


#### **DLO Brightspace**


![DLO](https://github.com/K3A101/Tech-matching-app/blob/main/assets/dlo-brightspace.png)

Een andere voorbeeld die ik had gezocht is dlo. Het is een informatie bron voor de vakken. Een enhancement die er wordt gebruikt, is dat alle vakken visueel te zien zijn als thumbnails. Ik heb javascript uitgeschakeld en DLO werk helemaal niet, ik zag alleen maar een witte scherm. Dus DLO is afhankelijk van Javascript om te werken. 




--- 

## Week 2

### Project Tech
  
- Stand up gedaan, even vertelleb wat ik alllemaal had gedaan de vorige week.
- Onderzoeken naar soort license voor open source en een kiezen die toepassend is voor eigen project.
- Bekijken welke community file zit binnen een open source project. 
- Kijk hoe de readme is gestructructureerd en de soort content die daarin komen. 
- weten wat de markdown markup language is. 
- Branch gemaakt voor eigen repository. 

### **1. Hoe is readme's zijn gestructureerd**
In github heb ik naar verschillende populaire repository gegaan zoals FontAwesome, Jquery en Darkreader. Om te kijken hoe ze hun Readme had geschreven. Met dit onderzoek kon ik uithalen wat de structuur is en de soort content die daar te vinden zijn. 

Wat ik heb gevonden zijn:
- Inhoudsopgave met soms link naar belangrijke bestanden.
- Table of content.
- Titel van het project.
- Een korte beschrijving over het project.
- Hoe je het project kan gebruiken. 
- Hoe je het project kan installeren.
- Korte instructie hoe je project kan toepassen.
- Link naar het project of websites.
- Nieuwe releases 
- Bug Fixes
- Wie heeft bijgedargen aan het project.
- Wie de makers zijn.
- Bronnen die ze hebbenn gebruikt.

> Ik ga zowieso beschrijven wat voor soort matching applicatie ga ik maken. Wat de feature is, voor wel vak, en waarom. 
  
### Jquery

![Jquery Repository]()

### Darkreader

![Darkreader Repository]()

### FontAwesome

![FontAwesome Repository]()

---

### **2. Community files in een open source project**
Verder ging ik onderzoek wat voor community files te vinden zijn in open source project. Darvoor ging weer naar dezelfde repositorys gegaan om deze bestaanden te zoeken. En kijkt wat gebruiken ze.

Soort Community files:
- COLLABORATION: wie allemaal heeft in het project bijgedragen.
- CONTRIBUTING: Hoe je kan bijdragen in het project. 
- ISSUE_TEMPLATE: een template die iedereen kan gebruiken wanneer ze een issue gaat maken. Om de bugs overzichtelijk te houden. 
- CODE_OF_CONDUCT: Regels die iedereen moet nahouden.
- CHANGELOG: een overzicht van alle verandering die binnen elk versie wordt gemaakt.
- SECURITY - Wat er wordt gedaan met exploits.
- GETTING_STARTED: Een gids hoe je de repository kan gebruiken.
  

> - Ik ga misschien een **issue template** maken voor **to do's**. Zodat ik weet wat ik elk week moet doen voor alle vakken. 
> - Een **collaboration bestand** zou handig zijn wanneer later in groepen gaan werken om te kijken wie allemaal aan de matching applicatie heeft gemaakt.
> - **Coduct of conduct** misschien samewerkings afspraken.


### **3.Soort licenties voor open source project**
Open source projecten zijn projecten die publiek beschikbaar zijn warmee je de broncode kan gebruiken modificeren en  destribueren 
Voor de volgende opdracht ging ik opzoek naar licenties die er wordt gebruikt voor open sources projecten:
- Creative commons - kan gebruiken alleen voor personal use
- Apache License 2.0 - 
- GNU GPLv3
- MIT
- ISC
- Unlicense

> Ik heb de license MIT gebruikt. Want het is veel gebruikt, en heeft een kort en krachtige terms and conditions. Verder wordt het gebruikt als een project npm packages bevat. Die ga ik aan de slag tijdens backend.


---
### Back-end 
Wat ik heb gedaan:
- Server aangemaakt 
- Npm packages geinstalleerd binnen de router. 
- Server starten met script.

**Geïntalleerde packages**
- match-sorter - filteren
- js-file downloader - to download files
- clipboard.js - om dingen te kopieren
- tooltip

### Front end 
- Html en css zetten in mijn applicatie


---

## Week 3

## Project Tech

- Scherm design gemaakt voor de HTML Pagina gemaakt
- Leren over markdown en in de readme geschreven over de feature die ik ga uitwerken.
- Applicatie huisstijl gemaakt.
- HTML en css Pagina's  maken.
- Geleerd over git version control en strategie.

**Git it Opdracht**
Als huiswerk heb ik een opdracht gedaan over de git version control en strategieën via de command line. Onderaan ga ik bespreken hoe ik commit bericht gaat schrijven en welke strategie gaat ik toepassen voor mijn eigen project.

**Favoriete version control commands:**
1. `git help everyday`→ Met dit command kun je een overzicht krijgen van allerlei git commands die je nodig hebt.
1. `git rev-parse --show-toplevel`→ Je krijgt de huidige repository naam te zien. Handig om te weten wanneer je een repo hebt gecloned.
1. `git shortlog` → Groepeert commits per auteur en titel. Het is handig om te zien wie heeft wat gedaan in een groep.
1. `git reset HEAD <file-naam>`→ Unstage een staged bestand.
1. `git checkout -b <branch-naam>` →  maakt een nieuwe branch en wordt meteen verandert naar die branch. 
1. `git log --follow -p --<file-path>` → laat alle commits van een specifieke bestand zien.
1. `git check-ignore *` → laat alle bestanden in .gitignore zien.
1. `git check-out <deleting_commit> -- <file-path>` → Herstelt verwijdert bestanden.
1. `git branch -m <nieuwe-branch-naam>` → geef huidige branch een andere naam.
1. `git ls-files --others` → laat alle untracked bestanden zien. 
1. Verwijdert een submodule:

    ```
    git submodule deinit <submodulenaam>
    git rm <submodulenaam>
    git rm --cached <submodulenaam>
    rm -rf .git/modules/<submodulenaam>
    ```



**HTML Paginas maken**
- Home pagina met de matches 
- Profiel pagina met overzicht van alle opgeslagen pagina's
- Detail pagina van een opgeslagen match pagina 


## Back end
- Ik heb theorie gelezen met de artikelen Introducing Express on MDN, Express Routing guide en using templates engine with Express. 
- Ik hen videos gekeken over Routing en Express
- Ik heb een server geschreven met express in [server.js]()
- Heb ik een paar routes gemaakt in mijn server voor de matching applicatie
- Ik heb een error handling gemaakt
- Public bestand map gemaakt om static files te serveren.
- ejs en Haml.js template engine geïnstalleerd.

### Geschreven server

```javascript
const express = require('express'); //module express gebruiken
const app = express(); //toevoegen aan applicatie
const port = 3000; //op de port 3000

//Route voor profielpagina's
app.get('/profiel', (req, res) => {
    res.send('Voor de profielpagina')
});

//een error komt als de route niet bestaat
app.use((req, res, next) => {
    res.status(404).send('Error 404: File not found')
}); 

//de server wordt gestart op port 3000
app.listen(port, () => {
    console.log(`Example app listening on port ${port}`)
});

```

---
# Week 4
## Project tech
- Mijn dev Environment opgezet
- kleur themas voor editor geinstalleerd 
- file iconen themas geinstalleerd 
- extensies geinstalleerd 
- linters en formatters geinstalleerd 
- Onderzoek gedaan naar linters en formatters 
- Onderzoek gedaan naar build tools
- Applicatie live gezet met Heroku
- Code refactored

## Backend 
- theorie gelezen over HTTP
- HTTP Status
- verder gewerkt aan mijn template engine 
- css toegevoed aan mijn html paginas
- ik heb een formulier gemaakt waar je gegevens kan invoeren en wordt opgeslagen in de server. 
- Mongodb verbonden met de applicatie

## Front-end
- Proberen het web api in mijn applicatie toe te voegen
- Javascript onderwerpen gelezen
- Coding Principes toegepast
