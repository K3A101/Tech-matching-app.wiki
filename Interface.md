# Het interface van de applicatie

## Inhoudsopgave
- [Wireflow](https://github.com/K3A101/Tech-matching-app/wiki/Interface#wireflow)
- [Wireframe](https://github.com/K3A101/Tech-matching-app/wiki/Interface#wireframe)
- [Applicatie Huisstijl](https://github.com/K3A101/Tech-matching-app/wiki/Interface#huisstijl-voor-de-matching-applicatie)
- [HTML Pagina's](https://github.com/K3A101/Tech-matching-app/wiki/Interface#html-paginas)
- [CSS](https://github.com/K3A101/Tech-matching-app/wiki/Interface#css)
---

Ik heb voor mijn concept een wireframe gemaakt om te laten zien hoe de applicatie uitziet. Verder heb ik een flowchart in de wireframe toegepast om te laten zien hoe de gebruiker de applicatie kan gebruiken. 

## Wireflow
Voor mijn applicatie heb ik een wireflow gemaakt, om de flow van de applicatie betere te begrijpen. Ik heb de schermen gemaakt het is later aangepast voor desktop. 
Op de schermen zit er niet heel erg gedetailleerd. De beHet is gewoon bedoeld om te kijken hoe het structuur is en de flow te laten zien. 

![Wireflow](https://github.com/K3A101/Tech-matching-app/blob/main/assets/wireframe.jpg)

> Hier is een [Miro Link](https://miro.com/app/board/uXjVOOeMBfI=/?invite_link_id=804729562952) om  de afbeeldingen beter te zien. 


## Wireframe
Voor de applicatie heb ik een mobiele  wireframe gemaakt. Maar later had ik gekozen om de applicatie voor desktop te maken. Uiteindelijk heb ik de interface toch responsive gemaakt. Hieronder kunt  u de wireframes zien. 

### Mobiele wireframe
![Wireframe van Applicatie](https://github.com/K3A101/Tech-matching-app/blob/main/assets/concept-wireframe.png)
![Wreframe van Applicatie](https://github.com/K3A101/Tech-matching-app/blob/main/assets/hifi-wireframe.png)

### Desktop Wireframe 
Dit is de desktop versie wireframe die ik heb gemaakt voor de de app.Hier heb ik details weggehaald. 
![Wireframe van Applicatie](https://github.com/K3A101/Tech-matching-app/blob/main/assets/wireframe-desktop-versie.png)

![Wireframe van Applicatie](https://github.com/K3A101/Tech-matching-app/blob/main/assets/wireframe-gebruiker-pagina.png)

## Huisstijl voor de Matching applicatie

![Applicatie huisstijl](https://github.com/K3A101/Tech-matching-app/blob/main/assets/huisstijl.png)

---
# Html pagina's 
Het was de tijd om mijn wireframe om te zetten, in html paginas. Voor backend heb ik gebruikt gemaakt van template engine om de html via de server te sturen naar de client. Ik heb niet precies dezelfde huistijl gebruikt van de wireframe dus er is een kleine verschil. Ook is de layout anders. 

Om het makkelijk voor mezelf te maken heb ik alles op een normale html en css bestand samengesteld en dan gekopieerd in de ejs template engine. Meer over ejs template engine [lees hier](https://github.com/K3A101/Tech-matching-app/wiki/Template-engine). Ik heb drie pagina's gemaakt  uit de wireflow die noodzakelijk zijn voor de functionaliteit. Voor de functionaliteit is er een **formulier pagina** nodig waar de gebruiker voorkeuren kan kiezen. Een **homepagina** waar de resultaten getoond worden. En een **gebruikers profielpagina** met de opgeslagen matches van de gebruiker.

### Formulier pagina
![Formulier](https://github.com/K3A101/Tech-matching-app/blob/main/assets/homepagina-matching-applicatie.png)

### Home pagina / Resultaten pagina 
![Homepagina](https://github.com/K3A101/Tech-matching-app/blob/main/assets/matches.png)

### Profiel pagina
![Gebruikers profiel pagina](https://github.com/K3A101/Tech-matching-app/blob/main/assets/profiel-pagina.png)


---

# CSS
Voor de stijling had ik een css bestand voor alle pagina's. Voor de header, footer, lettertype en kleurpalletten. 

```css
/* STYLE.CSS */


/********************/
/* Algemene stijlen */
/********************/

/* Kleur pallette voor de applicatie */
:root {
    --heading-kleur: #605AD5;
    --heading-tekst: 'colendra', 'lato', sans-serif;

    --achtergrond-kleur-1: #8FA6E9;
    --achtergrond-kleur-2: #f2f1ff;
    --achtergrond-kleur-3: #FFFFFF;

    --links-kleur: #462A78;
    --actief-link: #8d52f1;

    --bodytekst-kleur: #414141;
    --bodytekst: 'brandon grotesque', 'lato', sans-serif;
    --links-tekst: #ffffff;

}
```
Verder heb ik per pagina een eigen css bestand gemaakt, om speciefiek stijling toe te passen. Voor nu dit manier te doen omdat het waren alleen maar drie pagina's. Maar voor de volgende keer ga ik aan de slag met een build tool. Want ik had niet de tijd om een build tool toe in te zetten. En ik vermijd om classes te gebruiken (soms moet gewoon).