# Opzet Tekst TV module
Het CMS bevat een module voor 'Tekst TV'. Deze werkt samen met de [play-out module](https://github.com/oszuidwest/teksttv) die als losse applicatie draait. Het CMS levert de data aan, de play-out module toont het op het beeld.

## Cyclus samenstellen
Tekst TV bestaat uit een zichzelf eindeloos herhalende cyclus. In het CMS kan deze cyclus opgebouwd worden. De cyclus bestaat uit verschillende blokken die in een onbeperkte hoeveelheid en samenstelling gebruikt kunnen worden.

Een blok toevoegen kan door de knop “Nieuw blok” en een blok te selecteren. Na het toevoegen kan een blok verwijderd worden met de “–“ bovenaan het blok. Een blok dupliceren kan met het vierkantje bovenaan het blok. De volgorde van blokken kan na het toevoegen vrij aangepast worden. 

<img width="800" alt="Scherm­afbeelding 2024-10-20 om 15 41 25" src="https://github.com/user-attachments/assets/e21cb696-78cb-42db-bffa-fa57dacea729">

### Typen blokken
Deze blokken zijn er. Mogelijk wordt dit in de toekomst nog aangevuld.

#### Artikelen
Toont een aantal artikelen uit een specifieke categorie of regio. Het aantal is instelbaar, en er zijn filters voor regio of categorie.

Het regio- en categoriefilter werkt als ‘OF’ selectie. Wanneer meerdere regio’s of categorieën geselecteerd worden, wil dit zeggen “pak berichten uit regio1 _OF_ regio2 _OF_ regio3” en niet “pak berichten die in regio1 _EN_ regio2 _EN_ regio3 vallen”. Alleen het aantal artikelen is verplicht. De rest optioneel.

<img width="800" alt="Scherm­afbeelding 2024-10-20 om 15 46 39" src="https://github.com/user-attachments/assets/97a6e368-1ae7-45fd-89f2-51ced9c33b74">

#### Afbeelding
Toont één afbeelding. Afbeelding wordt geüpload in WordPress en het is mogelijk om een begin- en einddatum op te geven. Wanneer geen begin- of einddatum is opgegeven zal de afbeelding altijd getoond worden. Het aantal seconden is per afbeelding in te stellen.

<img width="800" alt="Scherm­afbeelding 2024-10-20 om 15 47 25" src="https://github.com/user-attachments/assets/124aba50-0811-48c6-bda2-f981d0c6c837">

#### Reclame
Toont een reclameblok, met een optionele afbeelding voor en na. Er zijn 10 reclamegroepen. Dit is om te voorkomen dat bepaalde campagnes in hetzelfde blok zitten.  Wanner er bijvoorbeeld twee slagers adverteren, kunnen hun campagnes in aparte groepen gezet worden. Zorg dat iedere groep minstens één keer in de carrousel verschijnt.

<img width="800" alt="Scherm­afbeelding 2024-10-20 om 15 49 07" src="https://github.com/user-attachments/assets/022c3860-1125-46b0-bea8-8cfaebb7c67e">

#### FM Programmering (nog niet af)
Toont de FM Programmering van deze dag. 

## Ticker samenstellen
De ticker is een balk die onderaan iedere slide verschijnt. Het CMS biedt opties om diverse boodschappen in de ticker te zetten. Ticker-berichten kunnen in een onbeperkte hoeveelheid en samenstelling gebruikt kunnen worden.

> [!NOTE] 
> Ticker-berichten worden niet automatisch afgebroken en mogen niet langer zijn dan wat het template kan tonen. 

<img width="1496" alt="Scherm­afbeelding 2024-10-20 om 16 18 07" src="https://github.com/user-attachments/assets/4b8e1c66-94ba-4018-94ba-da68ad111730">

### Typen ticker-berichten
Deze ticker-berichten zijn er. Mogelijk wordt dit in de toekomst nog volledig herzien.

#### Nu op FM
Toont aan de hand van de ingevoerde programma's in het CMS de tekst "Nu op Radio Rucphen: {{programmanaam}}". Dit is nu hardcoded, als het systeem multi-omroep uitgerold wordt, gaat dit op de schop.

#### Straks op FM
Toont aan de hand van de ingevoerde programma's in het CMS de tekst "Straks op Radio Rucphen: {{programmanaam}}". Dit is nu hardcoded, als het systeem multi-omroep uitgerold wordt, gaat dit op de schop.

#### Vrije tekst 
Eigen op te geven tekst.

## Reclamecampagnes
Een reclamecampagne bestaat uit een of meerdere slides. Een campagne kan in een groep ingedeeld worden voor flexibele planning. Er zijn 10 reclamegroepen. Dit is om te voorkomen dat bepaalde campagnes in hetzelfde blok zitten. Wanner er bijvoorbeeld twee slagers adverteren, kunnen hun campagnes in aparte groepen gezet worden. 

Een campagne staat doorgaans gelijk aan één uiting die uit een of meerdere slides kan bestaan.

<img width="1496" alt="Scherm­afbeelding 2024-10-20 om 16 42 55" src="https://github.com/user-attachments/assets/ee00e68a-617e-40e8-9375-6b453d59323b">

### Opties per campagne

#### Slides
Een campagne bestaat uit een of meer slides die als afbeelding geüpload kunnen worden. Het aantal slides per campagne is onbeperkt. Na het uploaden kan de volgorde van de slides aangepast worden door te slepen.

#### Datum in en datum uit
Start- en einddatum van de campagne. Indien niet ingevuld: campagne start direct en eindigt nooit.

#### Seconden per slide
Aantal seconden dat één slide in beeld is. Handig bij campagnes die uit verschillende slides met kleine wijzigingen per slide bevatten.

#### Groep
Groepeer de campagne in een van de tien groepen. Vergeet niet dat iedere groep met commercials als blok ingepland moet worden in de cyclus.