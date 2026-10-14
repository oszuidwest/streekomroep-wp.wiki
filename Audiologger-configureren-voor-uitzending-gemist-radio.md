Dit thema biedt 'uitzending gemist' voor radioprogramma's. De opnames zelf komen van een audiologger die buiten WordPress draait en ieder uur een audiobestand via https beschikbaar maakt. Het thema slaat zelf geen audio op, maar linkt alleen naar die bestanden.

## Audiologger
De audiologger draait op een aparte server. Hoe je die opzet, bepaal je zelf. Streekomroep ZuidWest gebruikt de [ZuidWest FM Audio Logger](https://github.com/oszuidwest/zwfm-audiologger). Die neemt ieder uur de stream op en serveert de opnames via `/recordings/<station>/`, met bestandsnamen als `2026-04-30-22.mp3`. Daarmee heb je meteen een compliance-archief voor het [Commissariaat voor de Media](https://www.cvdm.nl).

## Instellen in WordPress
Ga naar **Radio instellingen** in het menu van WordPress en vul daar de velden bij 'Radio - Audiologger' in:

| Veld | Wat vul je in |
|------|---------------|
| **Uitzending gemist inschakelen?** | Zet dit aan om de opnames op de programmapagina's te tonen. |
| **Locatie audiologger** | De url naar de bestanden, met `<date>` op de plek van de bestandsnaam. Bijvoorbeeld: `https://audiologger.example.nl/recordings/zuidwestfm/<date>.mp3` |
| **Bestandsnaam uren** | Het formaat van de bestandsnaam, in de [date-syntax van PHP](https://www.php.net/manual/en/datetime.format.php). Gebruik `Y-m-d-H` voor de ZuidWest FM Audio Logger. |
| **Bewaarperiode** | Het aantal dagen dat de audiologger opnames bewaart. Houd dit gelijk aan `keep_days` in de configuratie van de audiologger, anders krijgen luisteraars links naar bestanden die al zijn verwijderd. |

## Wat de luisteraar ziet
Op de pagina van een gepubliceerd radioprogramma verschijnt een blok 'Uitzending gemist'. Daarin staat voor ieder uur waarop het programma volgens de programmering uitgezonden werd een link naar de opname, gegroepeerd per dag. Het lopende uur staat er nog niet bij. Een programma zonder programmering krijgt geen uitzending gemist.

> [!NOTE]
> De extensie staat vast in **Locatie audiologger**. Als de stream van codec wisselt (bijvoorbeeld van mp3 naar aac), kiest de audiologger een andere extensie en kloppen de links niet meer.
