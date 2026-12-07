# pakkie-an-regels

Openbare herkenningsregels voor de Pakkie-an app. De app haalt `regels.json` hooguit elke 6 uur op.
Een kapot bestand breekt niets: de app controleert het eerst en valt anders terug op de vorige of de ingebouwde versie.

Een nieuwe winkel of bezorger toevoegen? Pas `regels.json` aan en verhoog `versie`.
Let op: de app gebruikt een online versie alleen als die minstens zo hoog is als de versie die in de app zit.

Een bezorger met een kaal codeformaat (zoals Aramex: 11 cijfers) krijgt `woorden`: de code telt dan alleen als dat woord in de mail staat. Dit veld werkt vanaf app-build met regels versie 3; oudere apps negeren het.

Onder **Releases** staan de APK's voor de update-melding in de app.
