### Modules
Onderstaande functies en variabelen worden uit een ander bestand dan `index.js` gehaald.

`function dataOpschonen(vraag)` uit modules/dataopschonen.js

`function voorkomDubbeleWaarden` uit modules/dubbelewaarden.js

`function sorteren` uit modules/fixsorteren.js

`function stringNaarNummer` uit modules/stringnaarnummer.js

`function verwijderHoofdletters` uit modules/verwijderhoofdletters.js

`function verwijderSpaties` uit modules/verwijderspaties.js

### Variabelen
* index.js:

`textInput` - HTML <input type="text"> element.

`submitInput` - HTML <input type="submit"> element.

`vraag` - De vraag die in het textInput element is ingevuld.

* modules/dataopschonen.js:

`oud` - Array met ruwe data

`cleanedData` - Array met opgeschoonde data na door alle functies gehaald te zijn.

`data` - De lokale dataset tot JSON omgezet.

`data[vraag]` - Zoekt in de array `data` naar `vraag`, dus filtert alleen antwoorden die aan de vraag voldoen.

* modules/dubbelewaarde.js: 

`string` - De variabele die aan de functie is meegegeven

`vandaag` - Datatype DATUM wordt opgezet

`maanden` - array die zorgt dat de maanden voluit geschreven kunnen worden
 
* modules/fixsorteren.js:

`waarde1, waarde2` - variabelen om zo vergeleken te kunnen worden

* modules/stringnaarnummer.js:

`Number` - Datatype Number, was eerst string.





### Functies

* index.js:

`veranderWaarde()` - zorgt dat variabele `vraag` verandert nadat het is verstuurd

* modules/dataopschonen.js:

`dataOpschonen(vraag)` - laadt het json bestand in, maakt nieuwe arrays, voert 4 functies voor cleaning uit, zet data in nieuwe array.
>`.then` - functies worden pas uitgevoerd ALS de data correct is geladen.

>`data.map` - nieuwe array met de data uit data inbegrepen.

`verwijderSpaties` - Module functie voor spaties weghalen

`verwijderHoofdletters` - Module functie voor hoofdletters klein maken

`voorkomDubbeleWaarden` - Module functie voor dubbele antwoorden die anders gespeld zijn hetzelfde te maken

`stringNaarNummer` - Module functie voor woorden omzetten naar getal en het type data ook Number te maken


Alle andere functies zijn vanuit JavaScript zelf ontworpen en gedocumenteerd.
