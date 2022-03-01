# Git Strategie en Version control

**Git it Opdracht**

Als huiswerk heb ik een opdracht gedaan over de git version control en strategieën via de command line. Onderaan ga ik bespreken hoe ik commit bericht gaat schrijven en welke strategie gaat ik toepassen voor mijn eigen project.

**Favoriete version control commands:**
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

    ```
    git submodule deinit <submodulenaam>
    git rm <submodulenaam>
    git rm --cached <submodulenaam>
    rm -rf .git/modules/<submodulenaam>
    ```

# Mijn git strategie
Ik heb een theorieen gelezen over welke strategie kan je gebruikengoog
- Korte Commits schrijven
- In het Nederlands blijven schrijven zodat het uniform blijft
- In gebiedende wijs commits schrijven 
- Project Tab gebruiken om een to do list bij te houden. 
- Git log gebruiken
- Back up maken via de branch.