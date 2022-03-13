## Inhoudsopgave
 - [Git strategie en version control](https://github.com/K3A101/Tech-matching-app/wiki/Git-strategie-en-version-control#git-strategie-en-version-control)
 - [Mijn strategie](https://github.com/K3A101/Tech-matching-app/wiki/Git-strategie-en-version-control#mijn-strategie)
 - [.gitignore](https://github.com/K3A101/Tech-matching-app/wiki/Git-strategie-en-version-control#gitignore)
---

# Git strategie en version control

#### **Git it Opdracht**
Als huiswerk heb ik een opdracht gedaan over de git version control en strategieën via de command line. Onderaan ga ik bespreken hoe ik commit bericht gaat schrijven en welke strategie gaat ik toepassen voor mijn eigen project.

#### **Favoriete version control commands:**
1. `git help everyday`→ Met dit command kun je een overzicht krijgen van allerlei git commands die je nodig hebt.
1. `git rev-parse --show-toplevel`→ Je krijgt de huidige repository naam te zien. Handig om te weten wanneer je een repo hebt gecloned.
1. `git shortlog` → Groepeert commits per auteur en titel. Het is handig om te zien wie heeft wat gedaan in een groep.
1. `git reset HEAD <file-naam>`→ Unstage een staged bestand.
1. `git checkout -b <branch-naam>` →  maakt een nieuwe branch en wordt meteen verandert naar die branch. 
1. `git log --follow -p --<file-path>` → laat alle commits van een specifieke bestand zien.
1. `git check-ignore *` → laat alle bestanden in .gitignore zien.
1. `git check-out <deleting_commit> -- <file-path>` → Herstelt verwijdert bestanden.
1. `git branch -m <nieuwe-branch-naam>` → geef huidige branch een andere naam.
1. `git ls-files --others` → laat alle untracked bestanden zien. 
1. Verwijdert een submodule:
1. `git rm --cached <bestand-naam>` → Hiermee kun je changes in untracken.

    ```
    git submodule deinit <submodulenaam>
    git rm <submodulenaam>
    git rm --cached <submodulenaam>
    rm -rf .git/modules/<submodulenaam>

    ```

## Mijn strategie
Ik heb een theorieen gelezen over welke strategie kan je gebruikengoog
- Korte Commits schrijven
- In het Nederlands blijven schrijven zodat het uniform blijft
- In gebiedende wijs commits schrijven 
- Project Tab gebruiken om een to do list bij te houden. 
- Git log gebruiken
- Back up maken via de branch.

### Waar doe ik mijn version control.
Er zijn drie manieren waar ik version control van git  kan doen: 
1. Text editor.
1. Command Line Interface.
1. GUI Github desktop

#### Text Editor
![Visual Studio code](https://github.com/K3A101/Tech-matching-app/blob/main/assets/visual-studio-code.png)

Ik werk grotendeels in mijn **text editor**, visual studio code. Want daar  staan alle bestanden van mijn applicatie. Het is daar voor mij overzichtelijker. In  Visual studio code heb je een built in terminal, met al mijn geinstalleerde CLI's. Dus dan gebruikt ik de CLI ook als het moet. 

Ik gebruikt de terminal UBUNTU/WSL. Verder heb ik in visual studio code ingelogd met mijn github account, zodat ik alle commits makelijk kan pushen in mijn repository. En je krijg te zien wat is verandert, welke bestanden untracked zijn en welke bestanden staged zijn om gepushed te worden. Het is handig wanneer je heel veel dingen hebt verandert in de repository. En belangrijk ik heb de interface gezoomd want ik kan die codes niet zien :smile:.

### GUI
![Github Desktop](https://github.com/K3A101/Tech-matching-app/blob/main/assets/github-desktop.png)

De **Github desktop** gebruikt ik, om repository te clonen en verwijderen in een lokaal bestand map. Ik moet alleen een URL hebben. Ik vind het efficienter dan alles in de terminal te doen. 

### CLI
![Command Line Interface](https://github.com/K3A101/Tech-matching-app/blob/main/assets/navigatie-naar-repo.png)

Ik heb windows dus ik moest veel doen voordat ik de juiste terminal  kon gebruiken. Ik gebruikt **de terminal** als ik de lokale repository moet starten met `git init`. Verder navigeer ik  mijn computer met de CLI, om de commands te leren. En wanneer ik kleine verandering maakt, gebruik ik de commands om die bestanden in github repository te plaatsen. 


---
## .gitignore
Gitignore is een bestand die je toevoegt aan een github repository. Een gitignore zorgt ervoor dat je bestanden en directories niet gepushed worden in je github repo. Dus als je iets aanpast in deze documenten, wordt het genegeerd door github. Kortom je kan niet veranderingen committen. 

### Waarom is gitignore belangrijk ?
Een gitignore bestand is handig voor bestanden die grote opslagruimte hebben. Bijvoorbeeld de node modules directory van npm packages. Ook wordt een gitignore gebruikt om gevoelige informatie te verbergen zoals database inlog gegevens.

In mijn gitignore heb ik:
- de node_modules directory
- lokale gecloned wiki
- .env bestand met database gegevens.

```
    <!-- In de gitignore -->

    node_modules/
    documentatie/
    Front-end/
    .vscode/
    static/
    .env
```