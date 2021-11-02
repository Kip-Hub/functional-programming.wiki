### Week 1

**Maandag 25 oktober**

Op deze eerste dag hebben we allereerst een intro gekregen over hoe de komende 6 weken er ongeveer uit gaan zien. Daarna hebben we een enquete ingevuld die dient als dataset, de opdracht is om deze met een script op te schonen (niet handmatig). Vervolgens heb ik kennis gemaakt met mijn support group, wat informatie gedeeld, en gedeeltelijk mijn dev environment opgezet. En tot slot het JSON bestand ingeladen met de volgende code:

```js
fetch('./data/tech-track-dataset.json')
    .then(results => results.json())
    .then(console.log);
```

***

**Dinsdag 26 oktober**

Mijn doel voor deze tweede dag was om wat specifiekere data te kunnen tonen (in plaats van een array van de gehele dataset), om zo een stapje dichterbij te komen bij het focussen op één vraag en het opschonen van die data. Met onderstaande code heb ik geprobeerd om de antwoorden op 1 specifieke vraag weer te geven. Ook heb ik na een nodige refresh van blok tech NPM weer aan de praat gekregen.

```js
fetch('/data/tech-track-dataset.json')
    .then(results => results.json())
    .then(data => {
        data.forEach(object => {
            console.log(object['Wat is je favoriete windrichting?'])
        })
    })
```




***

**Woensdag 27 oktober**

Deze ochtend hadden kregen we een presentatie over het begrip Functional Programming en wat het precies is, iets wat voor mij tot nu nogal onbekend was. Na deze presentatie heb ik een poging gedaan om de (minimale) code die ik tot nu had om te schrijven naar een meer functionele programming manier. Dit heb ik gedaan door bijvoorbeeld het fetchen van de JSON, en het tonen van data in aparte functions te zetten.

```js
async function fetchData(url) {
    try {
        const response = await fetch(url);
        const data = await response.json();
        return data;
    } catch {
        console.log("Can't fetch data");
    }
}

function parseWindrichting(Arr, key) {

    const final = Arr.map((item) => (item[key]).toString().toLowerCase());
    final.sort();
    return final;
    // return Arr;
}
```


***

**Donderdag 28 oktober**

We begonnen deze donderdag met een live-coding sessie van Robert. Deze was erg nuttig, maar zorgde er wel voor dat ik na afloop erg twijfelde over of hetgeen wat ik tot nu had wel 'goed' is. Na Robert ernaar gevraagd te hebben bleek dat wat hij liet zien niet per sé de enige en enig juiste manier is om iets op te lossen, maar gewoon één manier. Dat heeft mijn zelfvertrouwen een erg nodige boost gegeven.

Vervolgens heb ik met hulp van Robert dit stuk code geschreven, wat van de gecleande data een nieuw object maakt, en dit object vervolgens in een tabel in de console weergeeft. Voorheen had ik het namelijk alleen zo dat ik van elke key een array van antwoorden toonde.

```js
let cleanedData = []

    for (let i = 0; i < data.length; i++) {
        cleanedData.push({
            fav_windrichting: windRichting[i],
            oogkleur: oogKleur[i],
            fav_huisdier: huisDier[i]
        })
    }

    console.table(cleanedData);
```


***


**Vrijdag 29 oktober**

Helaas was het voor mij vandaag niet mogelijk om aanwezig te zijn wegens werkzaamheden rond Eindhoven centraal (wat mij uren extra reistijd had opgeleverd). Vandaar dat ik besloot om thuis de slides van de theorie over Refactoring en Debugging door te nemen. Daarna ben ik aan de slag gegaan met het tonen van data in de DOM van mijn project (ipv het console loggen van de data). Dit is (deels) gelukt met de volgende code:

```js
showCleanedData(windRichting);

function showCleanedData(data) {

    const container = document.querySelector("ul");
    for (let i = 0; i < data.length; i++) {
        container.insertAdjacentHTML('beforeend',`<li>${data[i]}</li>`);
      }
}
```

Het probleem hiermee is echter dat het alleen de array met antwoorden van één vraag kan tonen, en niet het array van de geheel opgeschoonde data (wat ik gisteren beschreef), omdat dit een array is van objecten. Dat is dus iets waar ik komende week nog mee aan de slag kan.

***

### Week 2

**Maandag 1 november**

* College apis
* Apis gezocht
* Random joke api
* College readmi/wiki

***

**Dinsdag 2 november**

* College over async 
* wiki gestructureerd
* stukje van joke api code herschreven
* week 1 opdracht uitgebreid

***

**Woensdag 3 november**

***
