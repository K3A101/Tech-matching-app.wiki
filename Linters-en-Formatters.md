# Linters en Formatters
- [Wat zijn linters?](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#wat-zijn-linters-)
- [Wat zijn formatters ?](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#wat-zijn-formatters-)
- [Voordelen](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#voordelen) 
- [Configuratie bestanden voor linters](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#configuratie-bestanden-voor-linters)
- [Hoe heb ik linters geïnstalleerd ?](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#hoe-heb-ik-linters-ge%C3%AFnstalleerd-)
- [Eslint](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#eslint) 
- [Stylelint](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#stylelint) 
- [Formatters](https://github.com/K3A101/Tech-matching-app/wiki/Linters-en-Formatters#formatters)


## Wat zijn Linters ?
Linters zorgt ervoor dat je weinig kans om logische fouten te maken. Het bekijk de code voor bugs en errors (*syntax*).

## Wat zijn Formatters ?
Formatters zorgt ervoor dat er een consistente gecodeerde stijl is. Dus een huistijl voor hoe je je code schrijft. Dus het maak je code mooeier en leesbaar.

### Voordelen
- Vermijd je bugs
- Help developers jou code door te nemen.
- Scheelt tijd en stress
- Geordend geschreven code kan een zelf een documentatie zijn.
- Verbeterd samenwerking.

---
## Configuratie bestanden voor linters
Linters en formatters hebben configuratie bestanden nodig om  de regels te plaatsen.

Voorbeeld:
- .editorconfig
- .eslintrc
- stylelint

## Hoe heb ik linters geïnstalleerd ?

### ESlint

##### **Stap 1: Eslint installeren**
Ik ging naar [eslint.org](https://eslint.org/docs/user-guide/getting-started) om te kijken hoe je een eslint linter kan installeren. Ik heb de linter als eem npm package toegevoegd aan mijn applicatie met de volgende commando: 

```npm install eslint --save-dev```

##### **Stap 2: Configuratie bestand maken**
Om een configuratie te maken, moest ik deze code toevoegen `npm init @eslint/config`. Daarna krijg je een lijst met verschillende vragen, om het bestand te maken in je eigen voorkeur. Er wordt een `.eslintrc `bestand gemmaakt.

##### **Stap 3: Regels plaatsen**

Toen ik de bestand opende, was er al een paar regels die werd geschreven..

```javascript
module.exports = {
    "env": {
        "browser": true,
        "es2021": true,
        "node": true
    },
    "extends": "eslint:recommended",
    "parserOptions": {
        "ecmaVersion": "latest",
        "sourceType": "module"
    },
    "rules": {
        "indent": [
            "error",
            4
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "double"
        ],
        "semi": [
            "error",
            "always"
        ]
    }
};
```
## Eslint Commando's

In de command interface kun je met eslint snelle verbetering toepassen in je code. Ik vond het echt een life saver. De command die ik heb gebruikt is een `npx eslint --fix`.Hiermee kunnen ik errors die ik niet begrijpt en vinden automatisch verandert. 
---

### Stylelint
Ik heb ook een linter voor CSS geïnstaleerd. Die heet Stylelint. Ik heb linter gevonden op de website [Stylint](https://stylelint.io/user-guide/get-started/). In de documentatie stond hoe ik de linter kan installeren.

##### **Stap 1: Stylelint installeren**
Ik ging naar [Stylint.io](https://stylelint.io/user-guide/get-started/) om te kijken hoe je de linter kan installeren. Ik heb de linter als eem npm package devDependencies toegevoegd aan mijn applicatie met de volgende commando: 

```npm install --save-dev stylelint stylelint-config-standard```

##### **Stap 2: Configuratie bestand maken**
Ik heb daarna een `.stylelintrc` configuratie bestand gemaakt in de root van mijn repository.json. 
.

##### **Stap 3: Regels plaatsen**
In dezelfde website heb krijg je een link van [regels](https://stylelint.io/user-guide/rules/list). Je krijgt  een lijst met al regels die je in het bestand moet plaasten. Tot nu toe heb ik alleen de regels geplaatst. Dus een array met de toegestane units die ik in css mag gebruiken. 

```javascript
{
  "rules": {
    "unit-allowed-list": [
        
        "px","em", "deg", "%"
    ]
  }
}
```

---
## Formatters

### Beautify
Een formatters  die ik heb gekozen is heet beautify. Het is vscode extensie die ik had geinstalleerd. De extensie zorgt ervoor dat alle code ordelijk onder elkaar wordt genested. Beautify werkt op alle bestanden zoals, css, html en javascript. 
 
