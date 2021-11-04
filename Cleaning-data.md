Om met data te werken is het in bijna alle gevallen noodzakelijk om eerst de ruwe data schoon te maken, dit houdt in dat je zorgt dat alles wat de  data onbruikbaar maakt zoals speciale tekens, spaties of oningevulde data vervangen of verwijdert wordt. Op die manier zorg je voor consistentie en is de data bruikbaar.

### Welke data moet opgeschoond worden?

Als voorbeeld neem ik een deel van de Dataset van de enquete.

```
{
      "Wat is je favoriete soort huisdier?": "Kat",
      "Wat is je oogkleur?": "Bruin",
      "Wat is je favoriete windrichting?": "Noord",
      "Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?": 8,
      "Kies zelf of je deze vraag beantwoord.": "Oke",
      "Wat is je favoriete datum?": "21/03/1995",
      "Wat is je favoriete datum, maar nu in tekst!": "Eenentwintig Maart Negentienvijfennegentig",
      "Wat is je favoriete zuivelproduct?": "Melk",
      "Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)": "Groen, Wit, Grijs",
      "Op welke verdieping van het TTH studeer je het liefst?": "2de verdieping",
      "Wat wil je worden als je groot bent?": "Webdeveloper / Webdesigner",
      "Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.": "Paleontoloog",
      "Kaas is ook een zoogdier?": "Wat.",
      "Als je later een auto zou kopen, van welk merk zou deze dan zijn?": "Maakt mij niet uit"
    },
```

Zoals je in de JSON hierboven ziet begint alles met een hoofdletter, iets wat niet bijzonder prettig werkt als je met de data aan de slag gaat. Verder zijn er dingen als scheidingstekens zoals `, `, `  `, of speciale tekens zoals `/`, `-`. De speciale tekens zorgen voor onnodige problemen wanneer je met de data gaat werken dus het kan verstanding zijn om deze te verwijderen. Bij de scheidingstekens is het vaak zo dat er niet één manier wordt aangehouden, dan is het handig om voor consistentie te zorgen door overal dezelfde scheidingtekens te gebruiken.

### Hieronder enkele methodes (met example code) die gebruikt kunnen worden voor het opschonen:

### toLowerCase()

```js
const sentence = 'The quick brown fox jumps over the lazy dog.';

console.log(sentence.toLowerCase());
```

### replace()

```js
const p = 'The quick brown fox jumps over the lazy dog. If the dog reacted, was it really lazy?';

console.log(p.replace('dog', 'monkey'));
```

### split()

```js
const str = 'The quick brown fox jumps over the lazy dog.';

const words = str.split(' ');
console.log(words[3]);
```

### slice()

```js
const animals = ['ant', 'bison', 'camel', 'duck', 'elephant'];

console.log(animals.slice(2));
```

## Sources

[Mozilla developer - toLowerCase()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase?retiredLocale=nl)  
[Mozilla developer - replace()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)    
[Mozilla developer - split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)  
[Mozilla developer - slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice?retiredLocale=nl)