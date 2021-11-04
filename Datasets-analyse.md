De dataset kan op meerdere manieren verbeterd worden om de antwoorden consistent te houden en geen onnodige extra waarden te krijgen.




De dataset kan op meerdere manieren verbeterd worden om de antwoorden consistent te houden en geen onnodige extra waarden te krijgen.

De analyse gaat over de waarden die ik verwacht en zie dat in de dataset voorkomt.


| Variabele                                                        | Probleem                                                             |
|------------------------------------------------------------------------------------------------|-------|
| Wat is je favoriete soort huisdier?:                                                                           | Hoofdletter / geen hoofdletter                                                              |
| Wat is je oogkleur?:                                                                           | Hoofdletter / geen hoofdletter                                                              |
| Wat is je favoriete windrichting?:                                                             | geen                                                                                        |
| Op een schaal van 1 tot 10, hoeveel zin   heb je in de Tech Track?:                            | geen                                                                                        |
| Kies zelf of je deze vraag beantwoord.:                                                        | lege antwoorden / vreemde tekens                                                            |
| Wat is je favoriete datum?:                                                                    | geen                                                                                        |
| Wat is je favoriete datum, maar nu in   tekst!:                                                | Typfouten, soort notatie (romeinse cijfers, arabische cijfers)                              |
| Wat is je favoriete zuivelproduct?:                                                            | geen                                                                                        |
| Welke kleur kledingstukken heb je aan   vandaag? (Meerdere antwoorden mogelijk natuurlijk...): | geen                                                                                        |
| Op welke verdieping van het TTH studeer   je het liefst?:                                      | Hoofdletter / geen hoofdletter, lege cellen, 'geen', x e of x of x e verdieping, leestekens |
| Wat wil je worden als je groot bent?:                                                          | : Verschillende notaties voor hetzeflde beroep, Hoofdletter / geen hoofdletter              |
| Wat wilde je later worden als je groot   bent, maar nu toen je zelf 8 jaar was.:               | Verschillende notaties voor hetzeflde beroep, Hoofdletter / geen hoofdletter                |
| Kaas is ook een zoogdier?:                                                                     | Vreemde tekens                                                                              |
| Als je later een auto zou kopen, van welk   merk zou deze dan zijn?:                           | 14: Verschillende notaties voor dezelfde auto                                               |


### API data analyse
De API omvat haast de hele inhoud van het Rijksmuseum + kunstwerken die niet tentoongesteld zijn met alle eigenschappen ervan. Hierdoor zijn er ongelooflijk veel variabelen en heb ik er dus een paar uitgekozen om te analyseren.
<table>
<tr>
<th>Variabele</th>
<th>Probleem</th>
<tr>
<tr>
<td>title</td>
<td>Geen, de titel is excact hoe het hoort. Je kunt een titel naar mijn mening niet aanpassen omdat elke titel uniek hoort te zijn </td>
</tr>
<tr>
<td>webImage.url</td>
<td>Kunstwerk kan geen beschikbare afbeelding hebben, waardoor de url ook niet zal bestaan en undefined kan worden</td>
</tr>
<tr>
<td>productionPlaces</td>
<td>Er kunnen meer plaatsen zijn waar een kunstwerk gemaakt is </td>
</tr>
<tr>
<td>longTitle</td>
<td>De titel bevat een jaartal, maar er is geen aparte variabele voor het jaartal dus daar kan niet op gefilterd worden.</td>
</tr>
<tr>
<td>id</td>
<td>ID moet uniek zijn en kan niet gevonden worden als hier aan gerommeld wordt zonder een aparte functie wat onnodig werk is</td>
</tr>

</table>

Het doel is dus om functies te schrijven die zorgen dat deze problemen niet meer zichtbaar zijn bij de nieuwe waarden.
