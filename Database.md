# Database
## Inhoudsopgave
- [Mongodb](https://github.com/K3A101/Tech-matching-app/wiki/Database#mongodb)
- [Van server naar Database](https://github.com/K3A101/Tech-matching-app/wiki/Database#van-server-naar-database)
- [Database voor mijn 'feature'](https://github.com/K3A101/Tech-matching-app/wiki/Database#database-verbinden-in-de-nodejs-en-compass)

---
# MongoDB
Om gegevens van de server op te slaan, hebben ga ik een database die aangebood wordt door de docent gebruiken. De Database die we gaan gebruiken is MongoDB atlas. Dus een Database as service (DBAAS). MongoDB is een cloud database, waar de gegevens in de cloud wordt bewaart. De gegevens in de `const matches = [...]` ga ik verplaatsen van de server naar de database. Ik heb gebruikt gemaakt van de [MongDB Atlas Guide](https://docs.atlas.mongodb.com/getting-started/).

Wat ik heb gedaan:
- mongoDB Atlas account maken
- Cluster maken 
- Collection maken
- Database verbinden in de MongoDB compass en node.js


## Van server naar Database
 Ik heb in mijn server een aantal gegevens geschreven die , zoals u hieronder ziet.  
```javascript
// Ik heb hier een array gemaakt van verschillende data

// server.js
const matches = [{
        "id": 1,
        "slug": "dress-1",
        "url": "dress-1.jpg",
        "kleur": "rood",
        "typeJurk": "zomerjurk",
        "gebruikersnaam": "Annabelle",
        "publicatiedatum": "12-07-2021",
        "beschrijving": "T'Challa, heir to the hidden but advanced kingdom of Wakanda, must step forward to lead his people into a new future and must confront a challenger from his country's past."
    }]
    //hier zijn de eigenschappen van elk match. 
  ```
  Als je veel van dit data direct in je code hebt, wordt het in de server.js een beetje onoverzichtelijk. Daardoor gaan we gebruik maken van de database dan kun je data toevoegen, opslaan en verwijderen. In mijn geval wil ik data opslaan, dus als de gebruiker de formulier invult komt er nieuwe data opgeslgen in de database. 


### Account maken
![MongoDB](https://github.com/K3A101/Tech-matching-app/blob/main/assets/mongodb-dashboard.png);
Om de mongoDb database te gebruiken heb ik, een account gemaakt. Als ik inlogt kom ik op de  dashboard. Zo ziet de database dashboard eruit.

### Cluster maken
Verder heb ik een cluster maken om de database live te maken soort van. Ik heb de gratis plan gekozen. Ik heb de cluster matchingApplicatie gegeven. Het duurde even voordat de verandering worden verwerkt. Hier is een beeld hoe de cluster eruit ziet heet.
![Cluster maken](https://github.com/K3A101/Tech-matching-app/blob/main/assets/database-cluster.png) 

### Collection maken
![Database](https://github.com/K3A101/Tech-matching-app/blob/main/assets/database-maken.png)
Collection is een andere woord voor database. Ik heb de database matches gegeven want daarin wordt informatie over de match opgeslagen. De naam van de collection moet wel iets te maken hebben met de type data die binnen de database komt.

### Documents
Documents bestaat uit een array van object met waarde. Het is geschreven als een json bestand. Lijkt op javascript maar dat is het niet. Dit is ongeveer het structuur van de database. Als u wilt dit namaken. 

```javascript
//server.js
//soort data die binnen de database moet komen.
 const matches = [
 {
// Documents
        "id": 1,
        "slug": "dress-1",
        "url": "dress-1.jpg",
        "kleur": "rood",
        "typeJurk": "zomerjurk",
        "gebruikersnaam": "Annabelle",
        "publicatiedatum": "12-07-2021",
        "beschrijving": "T'Challa, heir to the hidden but advanced kingdom of Wakanda, must step forward to lead his people into a new future and must confront a challenger from his country's past."
}]
```
---

### Database verbinden in de node.js en Compass 
Om een connectie te maken met je database moest ik een aantal stappen nemen. 
Wat ik nodig heb zijn:
1. Een database user maken 
1. Ip adress whitelisten
1. Mongodb compass op computer installeren
1. Mongodb package in applicatie installeren. 


#### Stap 1: Database user maken
Eerst moest ik een database user maken. Die vind je bij de database access.  Ik heb een gebruikersnaam en wachtwoord verzint. De gebruikersnaam en de wachtwoord van de database zijn gevoelige informatie die niet handig is om in github te komen. Dus ik heb ze geplaats in een .env bestand. De database user gegevens  ga  ik straks gebruiken  in een URL om verbinding te maken op database via de GUI en node.js. 

- [Bekijk hoe een .env bestand werkt](../VOORBEELD.env)

#### Stap 2: Database verbinden op Mongodb Atlas
Op mongodb bij database, het knopje 'connect' klikken.<br>

![Connect Knop](https://github.com/K3A101/Tech-matching-app/blob/main/assets/database-verbinden.png)

#### Stap 3:  Manieren om database te verbinden
 Dan krijg je drie manieren hoe je je database kan verbinden. Met **de Command Line interface Mongo shell**, Met **node.js** en via de **Mongodb Compass GUI**. Voor mijn project, heb ik gebruik gemaakt van de Mongodb Compass en node.js. 
 
![Verbinding manieren](https://github.com/K3A101/Tech-matching-app/blob/main/assets/verbinding-manieren.png)

#### Stap 3: Connectie string aanschaffen
Om de connecties te maken wordt een 'connection string' aangeboden. Het is een string of URL dat bevat je clusternaam, wachtwoord, gebruikersnaam en de database naam. Om een wachtwoord en een gebruikersnaam te maken moet je, een database user maken. 

Zo ziet een connectie string eruit:
```
mongodb+srv://<username>:<password>@clusternaam.dk291.mongodb.net/myFirstDatabase?retryWrites=true&w=majority
```
Dit connectie string heb ik in mijn env.bestand geplaatst.

---

#### Connecties in  Mongo Compass
![Database gegevens](https://github.com/K3A101/Tech-matching-app/blob/main/assets/new-connection-gui.png)
Om de database te verbinden in de GUI, heb ik de string gekopieerd en dan op connect geklikt. Dan krijg een overzicht van al mijn databases en collections die ik heb gemaakt. Hier al heb ik de data die in de server waren geplaast in Mongo DB. Hier ziet u een voorbeeld van de gegevens die opgeslagen zijn in de collection. 
![Collection document](https://github.com/K3A101/Tech-matching-app/blob/main/assets/gegevens-db.png)



##### Data importeren in Mongodb Compass
Om de data te importeren heb ik de dynamische data uit mijn server gehaald en binnen een match.json bestand geplaatst. Via de GUI kon ik een bestand importeren en ik heb de json uit windows explorer gekozen. En al die data komen in de database terecht. 

```javascript
// match.json
[
 {
        "id": 1,
        "slug": "dress-1",
        "url": "dress-1.jpg",
        "kleur": "rood",
        "typeJurk": "zomerjurk",
        "gebruikersnaam": "Annabelle",
        "publicatiedatum": "12-07-2021",
        "beschrijving": "T'Challa, heir to the hidden but advanced kingdom of Wakanda, must step forward to lead his people into a new future and must confront a challenger from his country's past."
}]

```

![Collection document](https://github.com/K3A101/Tech-matching-app/blob/main/assets/gegevens-db.png)

#### Connecties in  Node.js
Om een connectie binnen de applicatie op te zetten, had ik ook de connectie string nodig maar er waren meer stappen die ik moest nemen.

##### Stap 1: Mongodb package installeren
Ten eesrte moest ik de `mongodb` npm package installeren. Ik heb het gedaan met de de commando `npm install mongodb`. 

##### Stap 1: Mongodb in app toeveogen
Daarna heb ik mongodb package toegevoegd met dit blok code.
```javascript
// Mongodb database in app verbinden.
const {MongoClient }= require("mongodb");
const {ObjectId }= require("mongodb");
const db = null;

//Database user toevoegen
async function connectDB() {
    const uri = process.env.DATABASE_URL; //connection string
    const client = new MongoClient(uri, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
    });
    try {
        await client.connect();
        db = client.db(process.env.DB_NAME); //database naam
    } catch (error) {
        throw error;
    }
}

//geef een bericht over dat er een connecties is gemaakt.
app.listen(port, () => {
    console.log(`Web server running on http://localhost:${port}`);
     connectDB().then(() => console.log("We have a connection to mongo"))
});
```

De database string connection is zoals ik heb gezegd, opgeslagen in de in een variabele die ik in de .env hebt gemaakt...

---

## Database voor mijn 'feature'
Wat ik wilde doen is, de voorkeuren filtreren op basis van de data die opgeslagen zijn in de database. Met een filtreren methode krijg de gebruiker matches op basis van de voorwaardes. Ik weet niet of het is gelukt. 

![Ingevoerde data in de terminal](https://github.com/K3A101/Tech-matching-app/blob/main/assets/ingevulde-formulier%20.png) <br>

![Het formulier](https://github.com/K3A101/Tech-matching-app/blob/main/assets/homepagina-matching-applicatie.png)

Als ik opties in het formulier aanvinkt, wordt de opties zichtbaar in de terminal. Wanneer ik op submit knop klikt, haalt de server de gegevens uit de database. Krijg ik dit te zien. 

Met de code `const matches = await db.collection("jurken").find({}}).toArray()`

![Data uit de database](https://github.com/K3A101/Tech-matching-app/blob/main/assets/resultaten-uit-formulier.png)

Met de `find({})`methode gaat de server op zoek naar all de data in de database. Bij de route voor de pagina heb ik de `insertOne()` methode gebruikt om de data in de database toe te voegen. 


