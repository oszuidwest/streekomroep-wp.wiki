Dit thema biedt ondersteuning voor 'uitzending gemist' van radioprogramma's op basis van een audiologger.

## Technische filosofie
In verband met de beperkingen van shared hosting wordt de audiologger op een aparte server gehost. Deze is bereikbaar via https en serveert ieder uur audio als mp3. Hiermee slaan we twee vliegen in één klap: de compliance recording voor het [CVDM](https://www.cvdm.nl/toestemmingen/lokale-omroep-beginnen) is op orde en we overtreden de voorwaarden van vele shared hosting-providers niet. 

## Audiologger configureren
Het aan jezelf hoe je zorgt dat ieder uur opgenomen wordt en beschikbaar is op een https-locatie. Een optie is het [audiologger-script](https://github.com/oszuidwest/audiologger) van Streekomroep ZuidWest gebruiken om ieder uur de radiostream op te nemen. Dit kan bijvoorbeeld op een [VPS van TransIP](https://www.transip.nl/vps/) draaien (#nospon).

