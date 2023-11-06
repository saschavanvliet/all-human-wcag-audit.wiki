
Lighthouse is een geautomatiserde test die veel voorkomende toegankelijkheidsproblemen kan testen. Echter, een geautomatiseerde test is nooit voldoende om een website goed op toegankelijkheid te testen. Hiervoor moet je nog een aantal handmatige tests uitvoeren en beoordelen. In het Lighthouse rapport staan een aantal handmatige checks genoemd, maar ook op de website van The A11Y Project staat een checklist. Deze zal ik gebruiken om de bestaande website mee te testen.


## Lighthouse test resultaat
Zie hier een screenshot van de accessibility test van de website: YouTube.

<img width="904" alt="Schermafbeelding 2023-10-18 004250" src="https://github.com/saschavanvliet/all-human-wcag-audit/assets/144007519/2b8b3245-a27b-4384-81dd-e108489ebb03">

 ### Verbeterpunten

- ``[user-scalable="no"]`` is used in the ``<meta name="viewport">`` element or the ``[maximum-scale]`` attribute is less than 5.
--> Het is belangrijk om rekening te houden met mensen die slecht kunnen zien. Zij zouden dan graag hun scherm wat groter willen maken en YouTube faalt hierin dus. YouTube dus de zoomfunctie moeten instellen.

- Bekijk het Lighthouse rapport en documenteer de problemen en de goede uitkomsten van de test in de Wiki.
- Schrijf bij elke onderdeel in je eigen woorden wat het betekent.
- Schrijf bij de problemen hoe je dit in code zou kunnen oplossen.


## Handmatige testen resultaten

[Aanpak](https://github.com/fdnd-task/all-human-wcag-audit/blob/main/docs/INSTRUCTIONS.md#aanpak-1)
- Lees de handmatige checks die in het Lighthouse rapport worden genoemd
- Vergelijk de lijst met de checklist van de A11Y Project checklist. Je zult dan zien dat hier (ongeveer) dezelfde checks staan maar dan anders georganiseerd
- Begin met het testen van de website met je keyboard, zoals beschreven in het artikel "How To Do an Accessibility Review - Start with the keyboard"
- Test de website met een screenreader, zoals beschreven in het artikel "How To Do an Accessibility Review - Try it with a screen reader"
- Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel "How To Do an Accessibility Review"
- Documenteer je bevindingen in de Wiki

### Keyboard navigatie test

### Screenreader test

### Interactieve elements test

### Headings and landmarks test