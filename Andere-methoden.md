Ik heb veel problemen gehad met het loggen van de data en dan te bewerken.
Ik had geen overzicht over waar welke data nou vandaan komt en kon geen specifieke waarden opvragen. Het beeld dat ik voor ieder antwoord ook de vraag moest hebben zorgde voor veel vertraging omdat de code ervan schrijven niet lukte. Uiteindelijk besloot ik dat ik slechts een keer de vraag hoef te vragen om alle antwoorden erop te krijgen. Er is veel gevarieerd in hoe de data opgeslagen, gelogd, bewerkt of opgevraagd wordt.

Hier zijn enkele benaderingen:

#### Server

Ik heb eerst een node server gerund in de terminal en zo resultaten opgevraagd.

Daarna besloot ik een express server te maken met ejs om data te kunnen renderen. Dit leverde meer problemen op dan dat ik tijd had dus besloot daar vanaf te stappen en te focussen op het maken van code voor het opschonen van de data.

MAMP server. Dit is de uiteindelijke methode die ik heb gebruikt want hiermee kan ik in de console van mijn browser goed de data zien en ben dit nu ook enorm gewend. Het is snel op te zetten en ben van plan dit vaker te gebruiken voor projecten omdat je het zo snel kan opzetten.

#### Data inladen

Een `require` werkt prima voor het inladen van de data en kan snel gebruikt worden als variabele.

```js
var dataset = require('./tt-dataset.json')
```
Fetch is juist handig om te zorgen dat bij een succesvolle of mislukte actie er een andere functie wordt uitgevoerd. Bij require zal het document namelijk niet lopen als de dataset niet bereikt kan worden.
```js
fetch('http://localhost:8888/tt-dataset.json') // laadt het JSON bestand in
		.then(data => data.json()) // als dit gelukt is, zal het het opgehaalde bestand omzetten in een json type 
		.then(data => { // daarna wordt er iets met de data gedaan.

```
#### Door de data loopen
oude methode 

```js
for (let i = 0; i < dataset.length; i++){
    for( var key in dataset[i])    {
```
Huidige methode
```js
dataset.forEach ((x, index) => {
    var oud = dataset[index]['Wat is je oogkleur?']
    // console.log(oud)
    if(oud === 'blauw'){
        console.log('iets')
    }
    else{
        console.log('niks')
    }
}
)
```
`forEach` werkt voor mij beter dan een for loop met i=0 etc omdat ik beter begrijp dat elk element los wordt behandeld dan een korte soort rekensom die mij in verwarring brengt.

#### chaining

Dit is een manier waardoor ik als ik een zoekvraag verstuur ik de functie `doeWat` in actie zet.
```js
let vulin = document.querySelector("input[type='text']")
let stuur = document.querySelector("input[type='submit']")
let tekst = document.querySelector("ul  ")
stuur.addEventListener('click', doeWat)

```



