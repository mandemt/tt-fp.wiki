### Dag 1 25 11 2021

Wat er gedaan is:

* Introductie gehad over het blok en de vakken.
* Repository gemaakt, gecloned op de schijf en in VSC geopend.
* Dataset aangevuld met eigen data, dataset geanalyseerd.
* problemen in de dataset beschreven.
* Package.json ingesteld met de nodige informatie.
* Dataset in repository gezet en geladen met een require en aangeroepen na npm start.

### Dag 2 26 11 2021

Het begon met het aanpassen van tekst. 

```js
dataset.splice(0, /\s+|[^a-z0-9]|wat| wil|is|je|wil|welke|welk| op |als|/gi, '')

```
Dit was een voorbeeld van hoe ik het probeerde. Uiteindelijk werkte replace toch beter maar je kunt niet zomaar op de hele JSON file
 ```js 
let dataset
``` 
een replace uitvoeren. Hoe het anders moet, ben ik nog niet achter en heb nog veel geprobeerd met kleine stukjes tekst, zoals de keys te bewerken en dat lukte wel maar kon niet bij de gehele dataset toegepast worden
### Dag 3 27 11 2021

Heb veel problemen gehad met het ophalen van alle data uit het .json bestand en met name om deze vervolgens te bewerken. Heb replace geprobeerd voor lange tijd, dit ging goed maar deze gegevens niet bewerken en ze vervolgens weer naast de antwoorden te zetten. Na veel tijd heb ik gekeken naar object.assign. De basis kon ik snel uitvoeren maar was ook weer veel trial & error. Dit houdt ik wel in gedachten voor later. Daarna besloot ik om een localhost te starten met een index.html die geserveerd wordt zodat ik de data wat beter kan zien dan in de terminal met alle errors erbij. Ik heb EJS als template gebruikt en dat is moeilijk om js-gerelateerde objecten te renderen omdat overal de <% en %> tags omheen moeten. Nu heb ik als tip gekregen om MAMP te downloaden zodat ik in een HTML pagina de console kan gebruiken om duidelijk de data te bewerken en te zien.