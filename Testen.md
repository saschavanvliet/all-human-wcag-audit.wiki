
Lighthouse is een geautomatiserde test die veel voorkomende toegankelijkheidsproblemen kan testen. Echter, een geautomatiseerde test is nooit voldoende om een website goed op toegankelijkheid te testen. Hiervoor moet je nog een aantal handmatige tests uitvoeren en beoordelen. In het Lighthouse rapport staan een aantal handmatige checks genoemd, maar ook op de website van The A11Y Project staat een checklist. Deze zal ik gebruiken om de bestaande website mee te testen. 

Naast de lighthouse test zijn er ook handmatige tests die je kunt doen op basis van de checklist van 'The A11Y Project'. Deze testen heb ik uitgevoerd voor YouTube en het resultaat hiervan is onderaan de pagina te vinden.


## Lighthouse test resultaat
Zie hier een screenshot van de accessibility test van de website: YouTube.

<img width="904" alt="Schermafbeelding 2023-10-18 004250" src="https://github.com/saschavanvliet/all-human-wcag-audit/assets/144007519/2b8b3245-a27b-4384-81dd-e108489ebb03">

 ### Verbeterpunten

- "``[user-scalable="no"]`` is used in the ``<meta name="viewport">`` element or the ``[maximum-scale]`` attribute is less than 5."

--> Het is belangrijk om rekening te houden met mensen die slecht kunnen zien. Zij zouden dan graag hun scherm wat groter willen maken en YouTube faalt hierin dus. YouTube dus de zoomfunctie moeten instellen.

- Attributen komen niet overeen met rol

--> Wanneer attributen niet overeenkomen met de rol, worden de aria-* attributen ongeldig gemaakt. Dit betekent dat het belangrijk is om de juiste attributen te gebruiken die specifiek zijn bedoeld voor de ARIA-rol die aan een element is toegewezen. 

--> Voorbeeld vanuit de site YouTube: `<div class="chip-container" tabindex="1" aria-label="Ontdekken">`. Hierbij matcht de gegeven naam 'ontdekken' niet met het icoontje dat er staat.

- Een html element heeft heeft 'lang' attribuut

--> Als een pagina geen 'lang'-attribuut specificeert, gaat een screenreader ervan uit dat de pagina in de standaardtaal staat die de gebruiker koos bij het instellen van de screenreader. Als de pagina niet daadwerkelijk in de standaardtaal staat, kan de screenreader de tekst op de pagina mogelijk niet correct aankondigen. Het is daarom belangrijk om het 'lang'-attribuut te gebruiken om de taal van de pagina expliciet aan te geven, zodat de screenreader de juiste taal kan herkennen en correct kan weergeven voor gebruikers die vertrouwen op deze technologie voor toegang tot de inhoud.

- Sommige links hebben geen duidelijke naam

--> Tekst van links (en alternatieve tekst voor afbeeldingen, wanneer ze als links worden gebruikt) die waarneembaar, uniek en focusbaar is, verbetert de navigatie-ervaring voor gebruikers van screenreaders. Het is belangrijk dat de tekst die als link fungeert, duidelijk en beschrijvend is, zodat gebruikers met een screenreader begrijpen waar de link naartoe leidt. Het helpt hen bij het effectief navigeren door de inhoud. 

--> Voorbeeld: Er staat bij een link 'naar kanaal gaan'. Hierbij wordt er echter niet gespecificeerd naar welk kanaal je toe wordt geleid. Dit is erg problematisch.

- Sommige elementen hebben een tabindex waarde groter dan 0

--> Een waarde groter dan 0 geeft een expliciete navigatievolgorde aan. Hoewel dit technisch gezien geldig is, leidt dit vaak tot frustrerende ervaringen voor gebruikers die afhankelijk zijn van ondersteunende technologieën. Dit komt doordat de volgorde van de elementen in de website niet meer overeenkomt met de logische volgorde van de inhoud. Een expliciete navigatievolgorde betekent dat elementen op een webpagina specifiek zijn genummerd om de volgorde van toegankelijkheid te bepalen. In code zou je dit kunnen oplossen door de tabindex een waarde te geven die groter is dan 1.

- `<video> elements contain a <track> element with [kind="captions"]`

--> Dit houdt in dat video's zelf geen caption hebben geimplementeerd op YouTube. 

## Handmatige testen resultaten

[Aanpak](https://github.com/fdnd-task/all-human-wcag-audit/blob/main/docs/INSTRUCTIONS.md#aanpak-1)
- Lees de handmatige checks die in het Lighthouse rapport worden genoemd
- Vergelijk de lijst met de checklist van de A11Y Project checklist. Je zult dan zien dat hier (ongeveer) dezelfde checks staan maar dan anders georganiseerd
- Begin met het testen van de website met je keyboard, zoals beschreven in het artikel "How To Do an Accessibility Review - Start with the keyboard"
- Test de website met een screenreader, zoals beschreven in het artikel "How To Do an Accessibility Review - Try it with a screen reader"
- Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel "How To Do an Accessibility Review"
- Documenteer je bevindingen in de Wiki

## Handmatige tests
Handmatige tests zijn van essentieel belang omdat ze in staat zijn om problemen met betrekking tot de toegankelijkheid van een website op te sporen. Soms worden bepaalde problemen namelijk over het hoofd worden gezien door geautomatiseerde tests, zoals bijvoorbeeld een lighthouse test. Hoewel computers bepaalde problemen kunnen identificeren, hebben mensen een beter begrip van de werkelijke gebruikerservaring. Door handmatige tests uit te voeren, kunnen we er zeker van zijn dat de website voor iedereen toegankelijk is. 

### Keyboard navigatie test
Sommige mensen zijn niet in staat een muis te gebruiken en vertrouwen op het toetsenbord om websites op websites te kunnen navigeren. Het dus erg belangrijk dat websites goed reageren op toetsenbordcommando's, zodat ze door iedereen gebruikt kunnen worden. Dit houdt in dat wanneer je op de tab-toets drukt, je op een logische wijze door verschillende delen van de website kunt navigeren. Belangrijke knoppen en velden moeten visueel gemarkeerd worden met een focus-ring, zodat je kunt zien waar je je bevindt op de site. Dit draagt bij aan het gemakkelijk gebruik van de website voor iedereen, inclusief mensen met specifieke behoeften. Bij YouTube vond ik dat de tab toets goed fungeerde als navigatie, omdat de blokken op een logische manier werden weergegeven. Zo werd ik van de header naar de sidebar naar de main genavigeerd. Op deze manier krijg ik op een logische volgorde een beeld van wat er in de website staat.

### Screenreader test
Over het algemeen doet de screenreader het best goed voor de site YouTube. Iets te goed als je het mij vraagt, want ik krijg hem nu helemaal niet meer uit. Er vielen mij wel een paar dingen op. Allereerst werd bijvoorbeeld de advertentie niet voorgelezen. Dit is gek, want als je slechtziend bent bijvoorbeeld wil je wel weten wat een bepaalde link is voordat je er op klikt. Ik ging vervolgens kijken bij het inspecteren en het bleek dat er geen alt aanwezig was in de specifieke advertentie. Daarnaast viel het me op dat de gebruikte screenreader niet goed Engelse teksten kon voorlezen. Dit is ook een limitatie, omdat je eigenlijk wil dat een screenreader zowel Engels als Nederlandse teksten kan voorlezen. Ten slotte zag ik dat de knop waarbij je shorts op YouTube af kan sluiten niet heel goed gedefinieerd was in de alt tekst. Er stond: niet geinteresseerd, maar dit is niet heel duidelijk. Ik zou bijvoorbeeld aanraden om neer te zetten: shorts afsluiten.

### Interactieve elements test
YouTube is op het gebied van interactieve elementen heel sterk. Zo is het heel erg duidelijk dat er iets gebeurt wanneer je hovert over een video op de site. Wanneer je over het plaatje heen hovert verandert dit namelijk in een video. Dat verschil is hieronder van links naar rechts te zien:

<img width="286" alt="image" src="https://github.com/saschavanvliet/all-human-wcag-audit/assets/144007519/434d8b0f-34fa-4583-9d7a-32397e95194a">

<img width="292" alt="image" src="https://github.com/saschavanvliet/all-human-wcag-audit/assets/144007519/3b1b3550-bac8-4a27-8ba4-914c72c937fe">


### Headings and landmarks test
Voor de koppen en landmark testen heb ik de site geinspecteerd. Ik heb hierbij gekeken naar of de site koppen heeft weergegeven aan de hand van een logische hierarchie. Ik kon hier echter geen duidelijk resultaat vinden qua koppen. Ik heb namelijk gezocht via de control f toets en dit gaf niet veel. Wanneer je de tab toets gebruikt word je wel goed genavigeerd naar de andere vlakken binnen het document. Hiermee wordt bedoeld dat je bijvoorbeeld bij de nav terechtkomt en dan niet ineens bij de main en daarna weer naar de nav.

<img width="461" alt="image" src="https://github.com/saschavanvliet/all-human-wcag-audit/assets/144007519/dfe93956-1065-44cc-a7ab-89720f78ecf2">
