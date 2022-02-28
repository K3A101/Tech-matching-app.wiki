# Template engines

# Template engine 

Met template engine kun je static template bestanden in mijn applicatie gebruiken.Ik heb twee template engines onderzocht namelijk:
- ejs

## Reden om ejs als template engine gekozen
Beide engines zijn makkelijk te gebruiken en schrijven. Daaro had ik twee van hen gekozen. Verder heb ik de template engine pug geinstalleerd. Hieronder ga ik stap voor stap beschrijven wat ik heb gedaan met de template engine. 

## Ejs Template engine

**Stap 1: ejs package geïnstalleerd.**
`npm install ejs`

**Stap 2: pug inzetten in applicatie.**
Ik heb een view engine gezet.

```javascript
const path = require('path');

//load view engine
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');
```

**Stap 3: Views bestand map gemaakt.**
Ik heb daarna een views bestand map in de root van de repository. In de bestand heb ik .ejs bestanden gemaakt om simpele html te schrijven. 


**Stap 4: ejs bestanden maken in views**
Ik heb een index.ejs bestand gemaakt en daarin heb ik een html geschreven.

**Stap 5: Template engine in de server plaatsen.**
Ik heb deze codes gebruikt:

```javascript
app.get('/', (req, res) => {
    res.render('index')
});
```
Ik heb de '/' home route  gemaakt en als respons de template index.ejs renderen via de server.

## Maken dynamic data in views
- Ik moet dan ejs tags gebruiken. `<% %>`
Ik kreeg elke keer een error met de tags maar ik moets een extension for ejs downloaden. 

- Output value. `<p> <%= variabele %> </p>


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

## Partials
Maak layout templates wanneer je codes weer hergebruiker bijvoorbeeld voor navigatie menu, footer, header, formulieren ect. Dan hoef je niet in elke views bestanden de codes copieren.  
- maak een partials  map binnen views map
- binnen de partials map maak je ejs bestanden met daarin html codes voor footer, header, forms, nav ect. Bijvoorbeeld nav.ejs, footer.ejs, header.ejs ect.
- to import partials files binnen de ejs bestanden in views moet je function include gebruiken. `<%- include('./Partials/nav.ejs')  %> `
- Dan hoef je alleen de navigatie code binnen de partials map aanpassen.
- tags om include te gebruiken `<%-  %> `


Css toegevoegd



## Extras 
Ik heb een layout.pug bestand gemaakt. Om de structuur te maken zodat ik niet elke keer de HTML moet schrijven.


### Links in template engine
Als je wil linken tussen de ejs bestanden, hoef je allen de route path gebruiken 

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
- `<%- %>`
 

### Bronnen
- [Node.js Crash course Tutorial](https://youtu.be/yXEesONd_54)
- [EJS github repository](https://github.com/mde/ejs)

---
# Serve static file
Niet alle bestanden wordt toegangleijk door de browsers en dat zijn static files. Die static bestanden ziijn bijvoorbeeld css, afbeeldingen, javscript. Om de browser toegang te krijgen aan de staische bestanden moet je aangeven welke bestand publiek zijn die zet je in de public bestand map.

Je gebruikt static middleware van express; `express.static()` 
`app.use( express.static('public'))` Dit betekent dat als ik een public bestand map maak alle bestanden daarin wordt beschikbaar als static files.



Bronnen:
[Node Js Crash course - Middleware](https://youtu.be/_GJKAs7A0_4)