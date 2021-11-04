### Modules
Onderstaande functies en variabelen worden vanuit een ander bestand dan index.js gebruikt.

`let API_KEY` - uit apikey.js

`function zoekFilter()` uit zoekfilter.js

`function maakRequest(id)` uit gebruikdata.js


### Variabelen

* API/index2.js

`stuurButton` - Knop om de tekst van het invulveld te 'versturen'.

* API/modules/gebruikdata.js

`apikey` - verborgen key afkomstig `apikey.js`

`request` - De aanvraag die nodig is om de data vanaf een online API te kunnen krijgen.

`ruweData, schoneData`  - Nieuwe arrays om uiteindelijk in de console.table de verschillen te presenteren

`data` - geparsde data uit de API omgezet naar een javascript object ipv string

`kunstwerken` - de 10 bijbehorende kunstwerken van de opgevraagde kunstenaar

`titel,locatie,afbeelding` - Eigenschappen van het artObject genaamd kunstwerk

* API/modules/zoekfilter.js

`invulveld` - HTML input[type="text"] element om de schilder in te voeren

`id` - De schilder die is ingevuld in het invulveld en ook meegegeven is in de API url.

* API/apikey.js

`API_KEY` - Key die je kunt krijgen via Rijksstudio account > geavanceerde instellingen op je account.

### Functies

* API/index2.js


* API/modules/zoekfilter.js

`zoekFilter()` - de hoofdlettergevoeligheid van het invulveld wordt voor drie kunstenaars verwaarloosd dankzij deze functie.

`maakRequest(id)` - Als bovenstaande gebeurd is, zal het id worden gebruikt in de functie maakRequest.

* API/modules/gebruikdata.js

`maakRequest()` - Zet de volgende functies in gang:

> `request.open` - geeft aan wat er met het request moet gebeuren en waar data vandaan gehaald moet worden. (GET = opvragen, dan de api endpoint)

> > `request.onload` - Tijdens het ophalen van de data worden onderstaande functies uitgevoerd:

> > `kunstwerken.forEach()` - Ieder kunstwerk wordt los behandeld binnen deze functie

> > > `ruweData.push()` - De niet opgeschoonde data wordt in de array gezet.





