# Template engine - EJS

## Inhoudsopgave
- [Waarom ejs template engine](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#waarom-ejs-template-engine)
- [EJs Template engine toevoegen in de server](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#ejs-template-engine-toevoegen-in-de-server)
- [Dynamische data maken in de template engines](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#dynamische-data-maken-in-de-template-engines)
- [Template engine Partials](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#template-engine-partials)
- [Belangrijke tags van ejs](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#belangrijke-tags-van-ejs)
- [Serve static files](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine#serve-static-file)

---



Met template engine kan ik static template bestanden in mijn applicatie gebruiken. De engine zort ervoor dat variabel van de server omgezet worden in dynamische data. Dus het wordt gecompiled als een statische HTML pagina. Het is handig om dan in HTML een pagina te maken.  Ik heb twee template engines onderzocht namelijk ejs en pug. Maar ik heb verder gewerkt met ejs engine.


## Waarom ejs Template engine
Het verschil tussen Ejs en Pug is de manier hoe je HTML schrijft. Bij Pug moet je een ander soort html schrijven dus je moet weer nieuwe taal leren, geen tijd voor. Terwijl bij ejs gebruik je gewoon html 5. Er is wel een kleine verandering. Je gebruikt Ejs tags `<% %>` om dynamische data vauit de server te plaatsen maar voor de rest moet je HTML gebruiken. Je kan ook stuk code linken vanuit een aparte bestand met de include functie.Voor mij is het makkelijk om mijn applicatie te maken. Hieronder ga ik stap voor stap beschrijven wat ik heb gedaan met de template engine. 

## EJs Template engine toevoegen in de server

### **Stap 1: ejs package geïnstalleerd.**
`npm install ejs`

### **Stap 2: Ejs inzetten in applicatie.**
Om de template engine in de server toe te voegen. Met 
Ik heb een view engine gezet in de server.

```javascript
const path = require('path');

//load view engine
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');
```

### **Stap 3: Views bestand map gemaakt.**
Ik heb daarna een views bestand map in de root van de repository gemaakt. In de bestand heb ik .ejs bestanden gemaakt om html te schrijven. 


### **Stap 4: ejs bestanden maken in views**
Ik heb een index.ejs bestand gemaakt en daarin heb ik een html geschreven. Ik heb gewoon de html van matching applicatie gekopieerd.

### **Stap 5: Template engine in de server plaatsen.**
Ik heb ik heb de `render()` methode gebruikt:

```javascript
app.get('/', (req, res) => {
    res.render('index')
});
```
Ik heb de '/' home route  gemaakt en als respons de template index.ejs renderen via de server.

## Dynamische data maken in de template engines
- Ik moet dan ejs tags gebruiken. `<% %>`
     Ik kreeg elke keer een error met de tags maar ik moets een extension for ejs downloaden. 
    [Hulpmiddel](https://stackoverflow.com/questions/59238175/visual-studio-code-isnt-recognising-ejs)

- Output value. `<p> <%= variabele %> </p>`


### Passing data in views 
```html ejs
<!-- Ejs bestand -->
<!-- output value -->
    <h1>Match heet <%= naam %> </h1>
    <p>Maker is <%= maker %> </p>
    <p>kleur van jurk is <%= kleur %> </p>
```


In de server
```javascript
//Route voor detail pagina's van de match 
//Voorbeeld van dynamische data
app.get('/match', (req, res) => {
    res.render('match-details', {
        id: 1,
        maker: 'Keisha',
        naam: 'Dress 1',
        kleur: 'rood'

    });
});

```

## Template engine Partials
Met partials maak je layout templates voor de footer, header, navigatie menu, buttons, formulieren ect. Dit doe je wanneer je dezelfde codes weer hergebruiken in meerdere webpaginas. Een voordeel is dat je alleen de code moet aanpassen in de partials map bestand. Dan hoef je niet in elke views Ejs bestanden de codes kopïeren.  
- maak een partials  map binnen views map
- binnen de partials map maak je ejs bestanden met daarin html codes voor footer, header, forms, nav ect. Bijvoorbeeld nav.ejs, footer.ejs, header.ejs ect.
- Om partials layout templates/ bestenden te importeren binnen de ejs bestanden in views moet je function `include()` gebruiken. `<%- include('./Partials/nav.ejs')  %> `
- Dan hoef je alleen de navigatie code binnen de partials map aanpassen.
- Tags om include te gebruiken `<%-  %> `


### In mijn partials
In mijn partials heb ik aantal bestanden gemaakt die ik kan gebruiken voor de applictie.

Ik heb een layout voor de header, de head en de footer.  Ik heb de head gebruikt zodra ik de algemene css bestand k kan plaatsen. Dan hoef ik niet bij elke pagina dezelfde stylesheets plaatsen. 



### Links in template engine
Als je wil linken tussen de ejs bestanden, hoef je allen de route path gebruiken.
Als je links wil gebruiken binnen de template engine. 

```html
<!-- In index.js -->
<nav>
        <ul>
            <li><a href="/voorkeuren">Formulieren</a></li>
        </ul>
</nav>

```

```javascript 
// In server.js
app.get('/voorkeuren', (req, res) => {
    res.render('formulier-voorkeuren')
});

```
## Belangrijke tags van ejs
- `<% %>` ejs tags 
- `<%= %>` output value
- `<%- %>`gebruik voor de require() function 
 

---
# Serve static file
De template engine die ik heb gekozen kan je gewoon html schrijven. Maar de vraag wordt, hoe kan ik de HTML stijlen met css  in template engine. Want nu ben ik in de backend, html aan het schrijven dus je kan niet zo maar een css bestand maken en dan linken. Want de browser heeft geen toegang tot die bestanden. De bestanden noemen we 'static files'. Die static bestanden zijn bijvoorbeeld css, afbeeldingen en javscript. Om de browser toegang te krijgen aan de statische bestanden moet je aangeven welke bestand publiek zijn die zet je in de public bestand map.

#### Stappen
- Directory 'public' maken
- Daarin je stylesheets, afbeeldingen en scripts plaatsen.
-Express built-in Middleware gebruiken om die static files publiek te maken;

Je gebruikt static middleware van express; `express.static()` 
`app.use( express.static('public'))` Dit betekent dat als ik een public bestand map maak alle bestanden daarin wordt beschikbaar als static files.

