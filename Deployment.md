# Applicatie op de web 
Een van de criteria voor project tech is, dat het applicatie beschikbaar moet zijn op andere apparaten. Dus ik moet de applicatie op de web zetten. De tool die ik heb gebruikt is Heroku. Heroku is een platform as service waar je website of apps kan hosten. De reden waarom ik heroku heb gekozen zijn:

1. Het is gratis, het eerste project is gratis.
1. Ik kan mijn github  repository koppelen aan heroku. Dus alle verandering via github wordt ook in heroku verwerkt.


## Hoe werkt het
- Inloggen met github account 
- Juiste repository zoeken en koppelen aan heroku
- Een procfile gemaakt
- De script aangepast zo de dyno kan werken. 
- Database verbinden. 

### Dyno 
Een dyno is de script waarmee de applicatie gestart wordt. Dus mijn dyno is npm run start dus node server.js. Dat is de standaard script naam die heroku gebruikt. Ik had eerst npm run start met nodemon, maar ik had gehoord dat dit zorgt voor foutmelding dus daardoor de heb ik twee scripts gemaakt. 

#### Procfile

Ik heb in mijn repository een procfile gemaakt. In een procfile kun je dynos configureren. Om eigen dyno's te maken, moet altijd starten met `web:` daarna komt de code die heroku moet uitvoeren. 

    Web: npm run start