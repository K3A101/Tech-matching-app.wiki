# Coding Principes
Coding principes zijn richtlijnen die men gebruikt om code te schrijven. Deze principes zorgt ervoor dat de geschreven code, leesbaar, houdbaar  en overdraagbaar is.

Voor front end moest ik mijn code 'mooi' maken door  'coding' principes toe te passen. Daarvoor moest ik onderzoek gaan doen aan die principes.  Ik heb de documentatie van  Clean code Javascript gelezen. IK heb een paar van die principes uitgehaald en in mijn project geimplementeerd. 

Om mij leven mijn leven makkelijk te maken heb ik nieuwe regels toegevoegd in de stylint en eslint. Dan wordt de meeste dingen voor mijn vastgesteld. 


## Coding Principes voor variabels
Voor variabels heb ik een paar nuttige regels gebruikt zoals:
- Een beschrijvende naam.
- Zelfde vocabulaire gebruiken.
- verklarende variabel.

Een voorbeeld vanuit mijn eigen code:

```javascript
const navigatieMenu = document.querySelector("header nav ul");
const hamburgerMenu = document.querySelector(".menu");
const images = document.querySelector(".images");
```


### Nieuwe rules in eslint en Stylelint
#### Eslint
```javascript
// Eslint regel
"camelcase": [2, {
            "properties": "always"
        }],

        "no-multiple-empty-lines": [
            "error", {
                "max": 2
            }
```
**"Camlecase"** regel zorgt ervoor dat ik alle variabel met camelcase schrijft. Aan de andere kant zorgt **"no-multiply-empty-lines"** voor dat ik niet onnodige witruimte in mijn code hebt. Ik heb de neiging om extra witruimte te laten en de code nooit meer opmaken. 

#### Stylelint 
Voor stylelint heb ik dit regel geplaatst. Dit voorkomt dat ik dezelfde properties schrjft binnen een css declaration. 

    declaration-block-no-duplicate-properties": [ true]


