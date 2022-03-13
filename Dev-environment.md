# Text editor
Ik gebruikt visual studio code. Ik had ooit atom geïnstalleerd, maar er werd later aanbevolen om met visual studio te werken dus ik heb verder gewerkt met de Visual studio code. 

Als opdracht heb ik onderzoek gedaan naar development tools om mijn text editor te aanpassen om beter te kunnen coderen.

Wat heb ik onderzocht zijn:
- [Kleur themas voor de text editor](https://github.com/K3A101/Tech-matching-app/wiki/Dev-environment#kleur-themas)
- [Bestand iconen](https://github.com/K3A101/Tech-matching-app/wiki/Dev-environment#bestand-iconen) 
- [Extensies](https://github.com/K3A101/Tech-matching-app/wiki/Dev-environment#extensies) 
- [settings.json](https://github.com/K3A101/Tech-matching-app/wiki/Dev-environment#settingjson)

--- 

## Kleur thema's
Ik heb verschillende kleur themas geïnstalleerd, ik wist wel dat er thema's waren maar ik gebruikt de standaard van visual Studio. Als ik een thema kiest moet ik even wennen. Ik heb uiteindelijk de **kleur thema Dracula soft** gekozen.

De thema die ik heb geinstalleerd zijn:
- Winter is coming dark blue
- Panda syntax
- Andromeda 
- Dracula official

#### Hoe zijn ze geïnstalleerd 
- Naar file bovenaan gaan.
- Preferences selecteren
- Color theme selecteren.

---
## Bestand iconen 
![File Icon theme](https://github.com/K3A101/Tech-matching-app/blob/main/assets/file-icon-theme.png)

Ik heb bestand iconen ingezet om, het overzichtelijk en mooier te maken. De standaard icoon thema van VS code is niet slecht. Ik heb de iconen geïnstalleerd in de extensies marketplace. De extensie heet **material icon theme**.

#### Hoe zijn ze geïnstalleerd 
- Naar file bovenaan gaan.
- Preferences selecteren
- File icon theme selecteren.

--- 

## Extensies
Extensies zijn toevoegingen die je leven makkelijke kan maken. Sinds ik visual studio gebruikt, heb ik verschillende extensie geïnstalleerd. Ik noem de extensies die handig is voor mij. 

- **Beautify**: Beautify maak je code ordelijk. Alle codes worden op de juiste plek genested. 
- **Live server**: Met live server wordt je browsers automatische ververst als je iets aanpast. Dan hoef ik niet elke keer ctrl + r drukken. 
- **Open in browser:** is een extension om de HTML pagina de openen in je browser met een shortcut. Ik vind het efficiënt zo. De short cut is ALT + B.
- **Markdown preview enhanced**: Hiermee kan je een preview van de markdown zien. Ik heb dit geïnstalleerd, omdat ik de standaard preview van visual sudio code is moeilijk te vinden, en de shortcut is echt lang. De extensie komt met icoon boven aan de rechterkant dus het is makkelijk te vinden. 

---

## Setting.json
In mijn repository staat een .vscode bestand map. Nu staat die in de gitignore bestand. In de map is de setting.json bestand te vinden. Hiermee kun je handmatig jouw voorkeuren aanpassen. Je kan ook naar settingsgaan om de kleur thema te veranderen. Al de verandering komt in de setting.json te staan in de vormn van javascript. 

Hier is de inhoud van mijn setting.json:
```json
{
    "workbench.iconTheme": "material-icon-theme",
    "workbench.colorTheme": "Dracula Soft",
    "workbench.preferredDarkColorTheme": "Winter is Coming (Dark Blue - No Italics)",
    "files.associations": {
    "*.ejs": "html"
},
"emmet.includeLanguages": {
    "ejs": "html"
},

"htmlhint.options": {
    "spec-char-escape": false,
    "doctype-first": false
}
}
```
Mijn workbench icon theme heeft de extensie material icon theme geactiveers.
Veder heb ik de Dracula color theme in mijn text editor geinstalleerd. 

De file associations  en de emmet .includeLanguages heb ik uit stack-overflow gevonden. Hiermee zorgrt ik ervoor dat visual studio de ejs als een taal herkent. Zodat ik geen error wanneer ik de ejs `<% %>` tags gebruikt.