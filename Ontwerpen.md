## Navigatie flow en file/route paths
### Navigatie ontwerp/flow
Het prototype van Game of Tones heeft een ingewikkeld navigatie systeem, wat per volumes werkt; Per volume heb je chapters, per chapter heb je subchapters en per subchapter heb je vier lessen van theoretisch naar steeds praktischer gericht. Voor dit project gaan we maar 1 volume weergeven. In de afbeelding hieronder kan je het design zien van de home navigatie, in de horizontale navigatie dots kan je navigeren per chapter; In de cirkel word de bijbehorende subchapters weergeven.
![home navigatie](https://github.com/beaupd/the-game-of-tones-chapterpage/blob/e359648e0b4c97e976b17745376c3985e40a5c53/assets/home_navigatie.png)
In de afbeelding hieronder is een les weergeven. Rechts midden in het scherm is een verticale navigatie per subchapter, binnen de subchapters zijn dus 4 lessen.
![vertical dots nav](https://github.com/beaupd/the-game-of-tones-chapterpage/blob/e359648e0b4c97e976b17745376c3985e40a5c53/assets/les_navigatie.png)
### Route paths
Om deze navigaties vorm te geven komt er dus een ingewikkelde nesting structuur of file system. In next is alles binnen de pages folder een route, hier zitten een aantal handige functionaliteiten in gebouwd. Zo kan ik met een soort dynamic routes werken door middel van "[variabel]" namen van paths binnen een bracket te zetten. In de afbeelding hieronder kan je een sketch zien van de navigatie flow
![flow of navigation](https://github.com/beaupd/the-game-of-tones-chapterpage/blob/0e515c1975fd1a83e9fa8fb9924aed2d6f66b0eb/assets/navigatie_flow.jpg)
Hieronder zie je een bedachte path file structure in NextJs voor de navigatie flow per volume dynamic path is er ook een index wat de intro pagina is van dat volume, zelfde geld voor de chapter.
![Next dynamic path structure](https://github.com/beaupd/the-game-of-tones-chapterpage/blob/b0ab7baeff2857a6bce4776049e46e6965f8829e/assets/path_structures.jpg)
De verschillende paths worden static gegenerate vanuit de lessen wat toch een "[les].js" file is; Deze wordt geheel vanuit een CMS (strapi) gecalled via http get requests/fetch.