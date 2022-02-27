# Template engines

Met template engine kun je static template bestanden in mijn applicatie gebruiken.Ik heb twee template engines onderzocht namelijk:
- Pug
- Hamljs 

Beide engines zijn makkelijk te gebruiken en schrijven. Daaro had ik twee van hen gekozen. Verder heb ik de template engine pug geinstalleerd. Hieronder ga ik stap voor stap beschrijven wat ik heb gedaan met de template engine. 

## Pug Template engine

### **Stap 1: Pug package geïnstalleerd.**
`npm install pug --save`

### **Stap 2: pug inzetten in applicatie.**
Ik heb een view engine gezet.

```javascript
const path = require('path');

//load view engine
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'pug');
```

### **Stap 3: Views bestand map gemaakt.**
Ik heb daarna een views bestand map in de root van de repository. In de bestand heb ik .pug bestanden gemaakt om simpele html te schrijven. 


### **Stap 4: Pug bestanden maken in views**
Ik heb een index.pug bestand gemaakt en daarin heb ik een simpele versie van html geschreven.

Voorbeeld:

```pug
doctype html 
html 
    head 
        lang nl 
        title Dit is de document titel
    body 
        h1 Ik heb een pagina gemaakt 
```

### **Stap 5: Template engine in de server plaatsen.**
Ik heb deze codes gebruikt 

```javascript
app.get('/match/opslaan', (req, res) => {
    res.render('save-match', {
        title: 'Jouw opgeslagen matches'
    })
});
```
Ik heb de route /match/opslaan gemaakt en als respons de template renderen via de server.


## Extras 
Ik heb een layout.pug bestand gemaakt. Om de structuur te maken zodat ik niet elke keer de HTML moet schrijven.

Hier is de layout die ik heb gemaakt voor de template:

```pug
html 
    head 
        title Matching Applicatie
    body
        block content
        br
        hr
        footer 
            p Copyright &copy; 2022
```

Om de layout in andere bestand te gebruiken moet ik de volgende codes gebruiken:
```pug
extends layout`

block content
//hier komt de content
h1 Heading 1
```