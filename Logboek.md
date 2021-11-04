### Dag 1 25 10 2021

Wat er gedaan is:

* Introductie gehad over het blok en de vakken.
* Repository gemaakt, gecloned op de schijf en in VSC geopend.
* Dataset aangevuld met eigen data, dataset geanalyseerd.
* problemen in de dataset beschreven.
* Package.json ingesteld met de nodige informatie.
* Dataset in repository gezet en geladen met een require en aangeroepen na npm start.

### Dag 2 26 10 2021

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


### dag 4 28 10 2021

De uitleg over chaining heeft mij geholpen om verder te komen dan waar ik vast liep.
Alles verwijderd.
Ik heb aan het begin van de dag MAMP gebruikt om via de HTML pagina in de browser de console te kunnen bekijken en ben zo verder gegaan. Het voorbeeld uit het begin van de les over chaining leerde mij hoe ik alle keys uit de dataset kan halen en door een functie te laten lopen, waar ik de dagen hiervoor alleen maar moeite mee heb gehad. Ik heb daarom om verder te komen dit example gebruikt om mijn eigen functies (spaties verwijderen, hoofdletters verwijderen en lege waarden te veranderen naar 'no data' ) te op te bouwen en door te werken aan het opschonen van de dataset. Ik weet nu hoe ik keys in een functie kan laten lopen en te verwerken met een return. Eerst veel problemen gehad met de opeenvolgende functies omdat alleen de eerste functie werkte, maar dat kwam doordat ik eerst geen return gebruikte maar een console.log omdat ik wilde zien wat er nou precies gebeurt.
Nu kan ik de antwoorden op een vraag naar keuze stellen door het zo te selecteren:
```js
woord = removeSpaces(data['Op welke verdieping van het TTH studeer je het liefst?']);

```
variabele `woord` laat ik dan door drie functies lopen en daarmee wordt het opgeschoond
Als er geen data is, komt er 'no data' te staan, net als bij veel nieuwsberichten die je ziet bijvoorbeeld map graphs


### dag 5 29 10 2021

Ik heb een input gemaakt waar ik een vraag kan invullen uit de dataset. De console.log stuurt dan een lijst terug met de antwoorden op deze vraag uit de dataset. Ik had veel moeite met de vraag 'Op welke verdieping van het TTH studeer je het liefst?', omdat er ook strings als antwoorden werden gegeven. Deze heb ik omgezet naar een getal, zo werd '2deverddieping' 2. Het probleem was alleen dat het type data nog geen Number was, maar een string. Dit zet ik om met dit command:

```js
function changeStringToNumber(string) {

	if(string === 'geen' | string === 'thuis' | string === 'niet') { // oplossen foute data
			return string.replace(string, 'no data')
	}	

	if( string ==='eerste') { // oplossen synoniemen en variaties voor 1
			string = string.replace(string, 1) // Het synoniem wordt vervangen door de content 3
			return Number(string)	// het datatype gaat van string naar Number
	}


```

Uiteindelijk wil ik de data ook printen in een lijst. Dit kan door een nieuw element aangemaakt wat de lijst wordt in HTML  `<li>`.
De content van dit element wordt dan gevuld met de gefilterde data variabele waardoor deze lijst geprint wordt.
Het enige probleem waar ik nog tegenaanloop, is dat de data niet ververst als ik een nieuwe vraag in het input formulier stuur.
```js
let lijst = document.createElement("li")
		lijst.textContent = volledig
		document.body.appendChild(lijst)
```

### dag 6 1 11 2021

Het lukt mij niet om de API direct aan de praat te krijgen op mijn lokale server. Daarom heb ik goed de documentatie gelezen en in ieder geval geprobeerd om de API in de browser met een URL te bereiken. De API komt van brickset.com en geeft inzicht in alle lego sets die publiekelijk zijn uitgegeven. 
De API die ik gebruik is alleen toegankelijk met een API key en een user hash (een soort versleuteling) die in de URL meegegeven moet worden.
De URL begint met de api server die je wilt bereiken. Die geef je parameters mee, om te beginnen de method. De methods staan in de documentatie. Een voorbeeld is getSets. Hiermee krijg je alle sets die voldoen aan de params die je meegeeft. Daarna komt in de URL de apiKey= te staan waar je de key meegeeft die ik via de mail heb gehad. Ook moet je ingelogd zijn met een Brickset Account. Deze hash kan ik bekijken met de method checkUserHash waarbij ik moet inloggen met mijn gegevens en dan de hash krijg. Als ik dus de URL met method, apiKey en userHash invoer, kan ik zoeken op sets uit bijvoorbeeld alles van het thema city uit 2020 en 2021 met de volgende params:  {'theme':'City','year':'2020,2021'} Je kunt nog veel meer parameters toevoegen om te zorgen dat je verfijnd in de resultaten. 

### dag 7 2 11 2021

Hoewel de API mij erg leuk leek om te gebruiken en ik er al veel ideeën bij kreeg, was de apiKey met de userHash erbij te moeilijk voor mij om te kunnen laden in de browser, wat nog het simpelste zou zijn hoopte ik. Ik kreeg problemen met CORS waarbij ik bepaalde gegevens zou moeten goedkeuren in de HTTP header, maar ik was te moeilijk voormij om in de localhost te doen omdat mijn server werkt via MAMP en ik geen invloed kan uitoefenen op hoe de server draait. Ik zou natuurlijk een express server kunnen opzetten en daarop verder gaan, maar dat is wat ik eerder ook al had geprobeerd en kwam niet verder door de problemen van express en kon daarom mij niet verdiepen in javascript. 

Toen stuitte ik op een API van het rijksmuseum genaamd rijksData, waar je collecties kan inladen en gegevens over de kunstenaar, of juist over een bepaald kunstwerk kunt opvragen zoals de kleuren die ervoor gebruikt zijn, of waar een schilderij is geschilderd en de afbeelding.

Ook was ik niet zeker of ik al meteen moest visualiseren dus heb daar een kleine opzet van gemaakt maar gelukkig ging het alleen over het opschonen van de data.

### dag 8 3 11 2021

De een na laatste dag om aan het project te werken was voor mij erg druk, de code die ik had kon tot nu toe alleen nog de data van het lokale json bestand opschonen en nog niet die van de API. Daarom zorgte ik eerst maar dat de locale data-opschoon code in orde was (clean code, nette variabelen en functienamen). Ook begon ik toen pas aan het maken van modules en dat viel gelukkig mee om te doen. Daarna is de rijksData opgeschoond met een andere methode van coderen. Met de lokale data lukte het mede dankzij het voorbeeld uit de functional programming examples om te chainen en de data door drie functies te laten lopen. Voor de API data vond ik het lastiger omdat de data nu uit een request komt. Daarom heb ik dit gemaakt aan de hand van een andere bron en vooral veel zelf proberen met console.log om te begrijpen waar ik nou eigenlijk naar kijk. Uiteindelijk is het opschonen hiervan ook gelukt.

### dag 9 4 11 2021

De laatste dag voor het mondeling heb ik enorm veel data opgeschoond en alles werkt nu foutloos. Verder de wiki opgezet en veel van het proces erin gezet, verder meer structuur aangebracht en sporen van oude benaderingen van de opdracht weggehaald voor een duidelijkere repository en de readme zit nu in elkaar met afebeeldingen. en maar om 15:00 ingeleverd en naar huis gegaan. 

 