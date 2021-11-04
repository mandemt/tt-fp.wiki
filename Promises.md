Ik heb weinig promises gebruikt omdat ik het een moeilijk concept vind. Wel helpt het bij het uitvoeren van functies op een volgorde die jij wenst en kan er erg veel aan hebben.
Ook wordt er return gebruikt om weer iets (bewerkt of hetzelfde) terug te geven aan de functie, wat bij het chainen zorgt dat de bewerkte waarden worden gebruikt in de volgende functie.

Een promise  Het wordt bijvoorbeeld gebruikt voor `fetch()` en daarvoor moet je wel begrip hebben van hoe het werkt.

Voor mijn lokale dataset heb ik ook `fetch` gebruikt als volgt:

```js

	fetch('http://localhost:8888/tt-dataset.json') // laadt het JSON bestand in
		.then(data => data.json()) // als dit gelukt is, zal het het opgehaalde bestand omzetten in een json type 
		.then(data => { // daarna wordt er iets met de data gedaan.

//chaining

```

de `.then` gebruik je om iets uit te voeren als iets gelukt of juist mislukt is. `.then` kan achter elkaar worden gezet om zo in een bepaalde volgorde functies uit te voeren.

`resolved` houdt ook in dat de functie goed is gegaan, en `rejected` als er bijvoorbeeld een error is ontstaan om zo te controleren dat functies wel goed lopen, maar niet alles in het script zal blokkeren. Deze elementen kun je meegeven tussen haakjes en een komma ertussen en dan later tussen haakjes weer zetten welke functie daar bij hoort.

Fetch is een makkelijke methode voor het ophalen van data heb ik geleerd.

Om meer te leren, heb ik daarom ook voor de API een XML request functie aangemaakt. Deze ziet er zo uit:

```js
let request =  new XMLHttpRequest()
request.open('GET', 'https://www.rijksmuseum.nl/api/nl/collection/?key=' + apikey + '&involvedMaker=' + id)
    request.onload = function () { // Als het request wordt uitgevoerd zal 
    let data = JSON.parse(request.response); // string uit de API wordt omgezet als JS object
     }
request.send


```
Ook hier zal er pas iets gebeuren als het laden goed is gegaan, dit is een iets complexere methode naar mijn idee maar doordat ik hier beter overzicht heb over wat er gebeurd, vind ik dit een fijnere methode.
