Het concept chaining was nieuw voor mij en moeilijk te begrijpen zonder code examples. Er stonden gelukkig code examples op de git van de tech track en ik heb die bestudeerd.

Chaining is eigenlijk het achter elkaar uitvoeren van functies met hetzelfde object. Normaal defineerde ik constant na het aanpassen van een object met een functie opnieuw. Met chaining wordt automatisch het aangepaste object meegenomen naar de volgende functie en zo kan je in meerdere stappen hetzelfde object blijven aanpassen.

Dit was het voorbeeld waarbij ik niet begreep wat er gebeurde:
<a href="https://github.com/cmda-tt/course-21-22/blob/main/fp/examples/chaining-cleaning/index.js">Bron</a>

```js

return data.map(obj => {
			Object.keys(obj).forEach(key => {
				obj[key] = removeCapitals(obj[key]);
				obj[key] = removeQuestionMarks(obj[key]);
				obj[key] = ifEmptyChangeToZero(obj[key]);
			})
```

Ik vond het moeilijk om te zien omdat ik ook nooit met objects had gewerkt en deze manier van functies uitvoeren niet meteen herkende.

Om het makkelijker te maken heb ik de namen aangepast, en console.log() uitgevoerd om te kijken wat welke functie doet en of hij het nog doet

Dat zag er zo uit:

```js
	return data.map(data => {	
		woord = removeSpaces(data['Op welke verdieping van het TTH studeer je het liefst?']);
		variabele = removeCapitals(woord);
		volledig = removeEmptyValues(variabele);
		console.log(volledig)

```

Ik heb ook inplaats van Object data.map gebruikt omdat ik zo mijn eigen data goed kon gebruiken in plaats van de voorbeeld data over courses etc.

Door steeds de naam te veranderen kan ik per regel zien wat er veranderd, en neem deze weer mee in de volgende functie. Hierdoor begreep ik eindelijk wat er gebeurde en heb ik uiteindelijk de namen weer aangepast naar alles hetzelfde. Maar dat hoef niet per se, scheelt wel veel extra variabelen.

Door duidelijker en statischer de code op te schrijven begreep ik vanzelf hoe het werkte en heb ik dit ook gebruikt op de code voor het opschonen van lokale data.