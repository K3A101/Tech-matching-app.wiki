# CLI
## Inhoudsopgave
- [Command line interface](https://github.com/K3A101/Tech-matching-app/wiki/Command-Line-Interface#command-line-interface)
- [Commando's](https://github.com/K3A101/Tech-matching-app/wiki/Command-Line-Interface#commandos-om-file-systeem-windows-explorer-te-navigeren)
- [Github lokaal beheren met CLI](https://github.com/K3A101/Tech-matching-app/wiki/Command-Line-Interface#github-lokaal-beheren-met-cli)
- [CLI met express.js en Node.js](https://github.com/K3A101/Tech-matching-app/wiki/Command-Line-Interface#cli-met-expressjs-en-node-js)
- [Terminal Opmaken](https://github.com/K3A101/Tech-matching-app/wiki/Command-Line-Interface#terminal-opmaken)
---
# Command Line Interface


 Tijdens dit project had ik gebruik gemaakt van de Command line Interface. Hieronder staat een beschrijving van wat command line interface is. 

> A command line interface (CLI) is a means of interacting with a computer programm where the user issues command to the program using successive lines of text. A program that handles the interface is called a shell. - Wikipedia.org


Ik heb verschillende CLI geïnstalleerd want deze blok is niet windows user friendly. Ik heb de UBUNTU CLI gebruikt want heeft dezelfde opbouw van de intergrated terminal van mac apparaten.

**CLI die ik had gebruikt:**
- UBUNTU/WSL (Bash Shell)
- Git CLI

```bash
# Structuur van een commando

[~] $ rm -f foo.txt
#Dit betekent dat het bestand foo.txt verwijdert moet worden. 
```

### Het doel van de CLI
In het algemeen was het de bedoeling om beetje kennis te hebben met het werken van de terminal omdat, de meeste servers zijn te beheren via een command line interface. En het hoort erbij als developers (denk ik). Voor mij is GUI for life. 

**Vaardigheden geleerd met de terminal:**
- File systeen navigeert net de 
- Version control met git
- Server starten 
- NPM packages installeren
- Github repository lokaal beheren 

---
Het duurde even om de terminal te snappen. Ik heb wel veel geleerd. Als ik de commando's herhaal, dan is het makkelijk om ze te onthouden. Ik ga verder de commando benoemen die ik heb geleerd tijdens dit project.

## Commando's om file systeem (Windows Explorer) te navigeren

1. `pwd` - Bekijk in welke bestand map/ directory bent in de file systeem.
1. `ls` - Maak eem lijst van alle inhoud binnen een directory
1. `cd` - Verandert je van directory
1. `touch` - maak je een nieuwe bestand 
1. ` mkdir` - maak je nieuwe bestand map/ directory
1. ` rm` - je verwijdert een bestan of directory
1. ` mv` - je een bestand of directory naar een andere plek/ of hernoemen
1. `curl` - gegevens overdragen van ergens zoals bij een Third Party Api
1. `sudo` - Je krijgt administrator rights als je het woord voor een commando plaats.
---
## CLI Shortcuts 
Ik heb een paar shortcuts ontdekt dat ik handig vind. Deze zijn:
- tab: Wordt de directory naam autocompleted. Sneller navigeren. 
- Ctrl + L: wordt de terminal interface schoon gemaakt, dus eerdere commands gaat weg.
- Ctrl + C: Stopt een process in de terminal.
- ls -l: Wordt de bestanden en de directories in een lijst opgezet. Het maakt het overzichtelijk. 
- Shift + insert om dingen in de terminal te plakken.


## Github lokaal beheren met CLI
Een belangrijke onderdeel van het Cli is Github lokaal beheren met de terminal. Ten eerste moesten we een repository op github maken. Deze had ik gecloned op mijn computer. Verder heb ik mijn github account  gekoppeld in de terminal. Dan kon ik met commando's commits pushes en andere versie control dingen doen. Hier zijn de commando's die ik veel had gebruikt. 

- `git clone`: om github repository te clonen
- `git init`: Bestaande repo te starten/ nieuwe repo maken
- `git add .`: om alle veranderingen (bestanden) voorbereiden om te comitten.
- `git commit -m "Bericht"`: Is een korte beschrijving van wat er is verandert.
- `git push`: Om alle bestanden en verandering te pushen naar de main branch op github.
- `git pull`: Om dingen van iemand anders in eigen repository te krijgen.
- `git rm --cached <bestandnaam>`: De bestand wordt untracked. 
- `git status`: Met dit commando kun je zien wat er verandert is en wat gepushed moet worden.
- `git config --global.user "gebruikersnaam"`: Mijn github gebruikersnaam invoeren.  
- `git config --global.email "mijnemail@gmail.com"`: Mijn github email invoeren.

Voor meer over commands te lezen moet u verder gaan naar [Git Strategie](https://github.com/K3A101/Tech-matching-app/wiki/Git-strategie-en-version-control).

---
## CLI met Expressjs en Node Js 
Voor de backend heb ik de cli gebruikt om de server te starten en verversen. De standard commando is `node server.js`. Maar ik heb de package nodemon gebruikt. Dan hoefde ik niet elke keer node server.js te gebruiken. Verder heb ik de terminal gebruikt om npm packages te installeren/updaten en verwijderen.Kortom de Terminal  is in ieder geval een console.log voor de server. Waar je soms foutmeldingen kan zien of data's uit de database.

- `npm init`: Boilerplate maken (package) .json bestand;
- `npm install/update/uninstall packagenaam`: Hiermee kun je npm packages installeren, Verwijderen en updaten.
- `npm run deploy`: Met dit script wordt de server gestaart. Script wordt aangemaakt in de package.json

---
# Terminal opmaken
Ik heb onderzocht dat je de terminal kan opmaken voor een betere werkflow. Voor mij hoeft het eigenlijk niet, ik werk niet veel met de terminal alleen voor version control. Ik vind de standaard layout van de CLI prima. Wat belangrijk is dat het doet wat het moet doen. 
Maar aan de andere kant heb ik wel de achtergrond van GIT cli doorzichter gemaakt. Zodat ik de programma daar achter zien.

![Transparante achtergrond van CLI](https://github.com/K3A101/Tech-matching-app/blob/main/assets/cli-opmaak.png)


