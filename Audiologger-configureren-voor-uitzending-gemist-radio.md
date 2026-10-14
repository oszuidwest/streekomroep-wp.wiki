Met dit thema kunnen luisteraars radioprogramma's terugluisteren. Een audiologger buiten WordPress zet ieder uur een audiobestand online. Het thema linkt naar die bestanden en slaat zelf geen audio op.

## Audiologger
De audiologger draait op een aparte server. Wij gebruiken de [ZuidWest FM Audio Logger](https://github.com/oszuidwest/zwfm-audiologger). Die neemt de stream per uur op en zet de bestanden onder `/recordings/<station>/`, bijvoorbeeld `2026-04-30-22.mp3`. De opnames dienen meteen als archief voor het [Commissariaat voor de Media](https://www.cvdm.nl).

## Instellen in WordPress
Ga naar **Radio instellingen** en vul de velden onder 'Radio - Audiologger' in:

| Veld | Wat vul je in |
|------|---------------|
| **Uitzending gemist inschakelen?** | Aanzetten om opnames op de programmapagina's te tonen. |
| **Locatie audiologger** | De url van de opnames, met `<date>` op de plek van de datum en het uur. Bijvoorbeeld: `https://audiologger.example.nl/recordings/zuidwestfm/<date>.mp3` |
| **Bestandsnaam uren** | Hoe `<date>` wordt ingevuld, in de [datumnotatie van PHP](https://www.php.net/manual/en/datetime.format.php). Voor de ZuidWest FM Audio Logger is dat `Y-m-d-H`. |
| **Bewaarperiode** | Aantal dagen dat de audiologger opnames bewaart. Zet hier hetzelfde als `keep_days` in de config van de audiologger, anders linkt de site naar bestanden die al weg zijn. |

## Wat de luisteraar ziet
Op de pagina van een gepubliceerd radioprogramma staat een blok 'Uitzending gemist', met per dag een link voor elk uur dat het programma volgens de programmering uitgezonden is. Het uur dat nu loopt staat er nog niet bij. Heeft een programma geen programmering, dan verschijnt het blok niet.

> [!NOTE]
> De extensie staat vast in **Locatie audiologger**. Wisselt de stream van codec, bijvoorbeeld van mp3 naar aac, dan krijgen de bestanden een andere extensie en werken de links niet meer.
