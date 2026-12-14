# pakkie-an-regels

Openbare herkenningsregels voor de Pakkie-an app. De app haalt `regels.json` hooguit elke 6 uur op.
Een kapot bestand breekt niets: de app controleert het eerst en valt anders terug op de vorige of de ingebouwde versie.

Een nieuwe winkel of bezorger toevoegen? Pas `regels.json` aan en verhoog `versie`.
Let op: de app gebruikt een online versie alleen als die minstens zo hoog is als de versie die in de app zit.

Een bezorger met een kaal codeformaat (zoals Aramex: 11 cijfers) krijgt `woorden`: de code telt dan alleen als dat woord in de mail staat. Dit veld werkt vanaf app-build met regels versie 3; oudere apps negeren het.

Staat de code alleen in een link (zoals bij 123accu met GLS), gebruik dan `linkCodes`: een patroon voor die link, met de code in groep 1. De app neemt alleen de code over en bouwt de volglink zelf. Oudere apps negeren dit veld; dat is veilig, ze vinden dan alleen geen code.

Onder **Releases** staan de APK's voor de update-melding in de app.

Bezorgmails ("je pakket is bezorgd") van een bezorger koppelt de app aan het pakket van de winkel via de track & trace-code (vanaf app-build met regels versie 4). De code moet dus te vinden zijn: in het onderwerp, in de tekst (`codes`) of in een link (`linkCodes`).

Vanaf regels versie 5 (app-build met PR 24):
- `negeerAls`: onderwerpen die nooit een pakket zijn, zoals een antwoord van een klantenservice (`Re: ...`).
- `coupons`: couponmails van een winkel (bijvoorbeeld AliExpress bij vertraagde levering). `bestelling` vindt het bestelnummer in de mailtekst (groep 1), `url` is de bestelpagina met `{bestelling}` erin. De app toont dan een knop "Coupon ophalen" bij dat pakket. Oudere apps negeren beide velden.
