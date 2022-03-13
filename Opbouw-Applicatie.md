## Inhoudsopgave
- [Opbouw van Aplicatie]()
- [Boilerplate maken]()
- [NPM Packages installeren]()
- [Server maken]()
- [Routes maken]()

---



# Opbouw van de applicatie
Om de applicatie maken heb npm en node.js geinstalleerd via de command line interface. Hiermee kon ik npm packages maken en van andere bestanden downloaden. 
- express en npm installeren
- Boilerplate (package json)
- npm packages (dependancies en devdependencies)
- express server maken met modules.
- Routes maken met app.method


## Boilerplate maken
Boilerplate is een andere naam voor packages. Ik moest een package maken.Je kan het het maken  met de command0 `npm init` of `npm init --yes`. Dan krijg je in de terminal een paar vragen die je moet invullen. Als je klaar bent wordt in de repo een package.json en package-lock.json bestand gemaakt. 

Zo maak je een boilerplate van de 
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
    "url": "https://github.com/gebruikersnaam/my_package.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/gebruikersnaam/my_package/issues"
  },
  "homepage": "https://github.com/gebruikersnaam/my_package"
}

```
- packages installeren

`npm install <package naam>`

- Packages verwijderen

`npm uninstall <package naam>`


Hier is de package van mijn eigen applicatie:
```javascript
{
  
  "name": "dress-matching-app", //naam van de package
  "version": "1.0.0", //package versie
  "main": "server.js", //de server waar de package gaat draaien
  "scripts": {//taken die npm kan uitvoeren.
  "start": "nodemon server.js", //dit taak zorgt ervoor dat de server opstart. Nodemon is ook een package die ik heb geinstalleerd
  "deploy": "node server.js", //dir taak zorgt ervoor dat de applicatie live gaat 
  "lint": "npx eslint *js" //hier wordt de eslint uitegevoer
  },
  "keywords": [ 
  "matching", 
  "drawing reference",  
  "fashion design"
  ],
  
  "author": "Keïsha Alexander",
  "license": "MIT", //voor dit project gebruikt ik MIT liscence
  "description": "A package for a matching application",
  "dependencies": { // dit zijn globale packkage die ik heb geinstalleerd. 
  "body-parser": "^1.19.2",
  "camelcase": "^6.3.0",
  "clipboard": "^2.0.10",
  "dotenv": "^16.0.0",
  "ejs": "^3.1.6",
  "express": "^4.17.2",
  "js-file-downloader": "^1.1.24",
  "lodash": "^4.17.21", 
  "match-sorter": "^6.3.1",
  "mongodb": "^4.4.1",
  "v-tooltip": "^2.1.3"
  
  },
  
  "devDependencies": { //dit zijn packages die ik specifiek voor deze applicatie heb geinstalleerd 
  "eslint": "^8.10.0", 
  "eslint-config-p5js": "^1.1.0", 
  "eslint-config-standard": "^16.0.3",  
  "eslint-plugin-import": "^2.25.4",  
  "eslint-plugin-node": "^11.1.0",  
  "eslint-plugin-promise": "^5.2.0", 
  "install": "^0.13.0", 
  "npm": "^8.5.2", 
  "prettier": "2.5.1",
  "stylelint": "^14.5.3", 
  "stylelint-config-standard": "^25.0.0"
  }
}
```

---

## Npm Packages installeren
In de NPM registry kun je verschillende packages toevoegen in je eigen applicatie. Hiermee heb ik eerst de volgende commando gebruikt `npm install package-naam`
Packages kun je op twee manieren installeren, global en lokal. 
De globale packages komen in je dependencies onderdeel en de lokale geinstalleerde  packages komen in de devDependecies te staan. Het verschil tussen die twee is dat globale packages komen in je systeem te staan je kan de package gebruiken binnen de terminal. Lokale packages,  wordt geinstalleerd binnen de directory waar je de applicatie bevindt.

Hier ziet u welke packages heb ik geinstalleerd:
```javascript 
 "dependencies": { // dit zijn globale package die ik heb geinstalleerd.
  "body-parser": "^1.19.2", //om data op te slaan met de post method
  "camelcase": "^6.3.0",//
  "clipboard": "^2.0.10",//je kant text kopieren
  "dotenv": "^16.0.0",// om gevoelig data in .env bestand te bewaren
  "ejs": "^3.1.6",//template engine die ik heb gebruikt
  "express": "^4.17.2",//server waar de applicatie is gemaakt
  "js-file-downloader": "^1.1.24",
  "lodash": "^4.17.21",
  "match-sorter": "^6.3.1",
  "mongodb": "^4.4.1", // database om gegevens van de server op te slaan
  "v-tooltip": "^2.1.3"//als je op een element hovert krijg je een tooltip
 },

  "devDependencies": {// dit zijn lokale packages die ik heb geinstalleerd.
  
  "eslint": "^8.10.0", //linter 
  "eslint-config-p5js": "^1.1.0", 
  "eslint-config-standard": "^16.0.3",
  "eslint-plugin-import": "^2.25.4",
  "eslint-plugin-node": "^11.1.0",
  "eslint-plugin-promise": "^5.2.0",  
  "install": "^0.13.0", 
  "npm": "^8.5.2", //npm registry om via commands npm packages te installeren
  "prettier": "2.5.1",// een formatter die ik heb geinstalleerd
  "stylelint": "^14.5.3",   //linter voor css
  "stylelint-config-standard": "^25.0.0"
  
  }
}
```
--- 
## Server maken
Stappen:
- Express installeren
- server.js bestand maken
- express package toevoegen in de server 
- Server schrijven 

### Express installeren 
Express is een web application framework voor node.js. Ik ga met express een 
server maken voor mijn applicatie. Om de express te installeren moest ik de Express package installeren  met de command `npm install express`. Ik kreeg in mijn directory een **node_modules** bestand die allerlei modules die in de applicatie kan toevoegen. De node_modules bestand heb ik in mijn .gitignore bestand geplaast. Zodat het niet committed wordt in github, want het neem veel ruimte. 

### Server.js bestand maken
Om een server te maken heb ik, server.js bestand gemaakt. Dit ga ik ook gebruiken voor de backend.  Ik heb de bestand gemaakt via mijn text editor Visual Studio code. De taal die wordt gebruikt om de server de schrijven is javascript. De server.js staat in de bovenste laag van de directory, naast de package.json.

### Express toevoegen in server
Ik heb mijn server bestand gemaakt en moet nu de server schrijven, hier heb ik de live demo van Sonja gevolgd en ook documentatie van express gebruikt. Ik heb gebruikt gemaakt van template van Hello World en van daar de code uitbreiden. 
Eerst moest ik de package express toevoegen door de function `require()` te gebruiken.
Hieronder ziet u hoe ik  een package toevoegt:

```javascript
// ik heb de express module geimporteerd
const express = require('express');
const app = express()

//voorbeeld uit mijn eigen server
const bodyParser = require("body-parser");
```
### Geschreven server
Hier is een manier hoe een server eruit ziet. 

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

### Routes maken
Wanneer de browser een request stuurt  met een HTTP method , de request wordt genomen door de server. De server stuurt dan een respons terug met de aangevraagde documenten terug naar de browser. 

##### Soorten HTTP METHODS:
- app.get: voor get request
- app.post: voor post request
- app.put
- app.use: als je middlewares wil gebruiken
- app.listen
- app.all
- app.deletes

- [Ander app.METHODS](http://expressjs.com/en/4x/api.html#app.METHOD);

```javascript
app.METHOD(PATH, HANDLER); 

//VOORBEELD ROUTE HANDLERS


//The root 
//Formulier pagina om voorkeuren voor jurken te invullen
app.get("/", (req, res) => {

  // TEMPLATE ENGINE
    res.render("index", {
        titel: "Kies jouw voorkeur"
    });
});

```
Structuur van routes Handlers:
- `app`: instance van express
- `app.get` De browser stuurt een request met de HTTP method get. 
- `"/"`:Dit is de root.  Is de path van de server waar de documenten zich bevindt.
- ` (req, res) => { res.render("index", {titel: "Kies jouw voorkeur", });`: Dit is de callback function/handler die code uitvoert wanneer de server de path vindt.  
-`(req, res)` zijn parameters van de callback function. Ze staan voor request en respons.
