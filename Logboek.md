### Week 1

**Maandag 25 oktober**

Op deze eerste dag hebben we allereerst een intro gekregen over hoe de komende 6 weken er ongeveer uit gaan zien. Daarna hebben we een enquete ingevuld die dient als dataset, de opdracht is om deze met een script op te schonen (niet handmatig). Vervolgens heb ik kennis gemaakt met mijn support group, wat informatie gedeeld, en gedeeltelijk mijn dev environment opgezet. En tot slot het JSON bestand ingeladen met de volgende code:

```js
fetch('./data/tech-track-dataset.json')
    .then(results => results.json())
    .then(console.log);
```

Online kwam ik meerdere manieren tegen om data te fetchen, bijvoorbeeld door een XMLHttpRequest te gebruiken, of door een promise te gebruiken. Ik heb uiteindelijk gebruik gemaakt van fetch omdat ik de qua code veruit de meest leesbare manier vind. 

***

**Dinsdag 26 oktober**

Mijn doel voor deze tweede dag was om wat specifiekere data te kunnen tonen (in plaats van een array van de gehele dataset), om zo een stapje dichterbij te komen bij het focussen op een specifieke vraag en het opschonen van de data. Met onderstaande code heb ik geprobeerd om de antwoorden op 1 specifieke vraag weer te geven. 

'Wat is je favoriete windrichting?' is in dit geval de key waarvan ik de waarde ophaal, eigenlijk niet een hele nette manier om data op te halen, maar ik hoorde van meerdere medestudenten dat het vervangen van keys vrij complex is. Dit heb ik voor nu in ieder geval even achterwege gelaten.

```js
fetch('/data/tech-track-dataset.json')
    .then(results => results.json())
    .then(data => {
        data.forEach(object => {
            console.log(object['Wat is je favoriete windrichting?'])
        })
    })
```

Ook heb ik na een nodige refresh van blok tech NPM weer aan de praat gekregen, maar achteraf realiseerde ik me dat dit eigenlijk niet per sé nodig is gedurende dit vak.

***

**Woensdag 27 oktober**

Deze ochtend hadden kregen we een presentatie over het begrip Functional Programming, wat het precies is, en hoe je het toe kunt passen (iets wat voor mij tot nu nogal onbekend was). Na deze presentatie heb ik een poging gedaan om de (minimale) code die ik tot nu had om te schrijven naar een meer functionele programming manier, aangezien ik tot op dat moment überhaupt geen gebruik maakte van functions. Dit heb ik gedaan door bijvoorbeeld het fetchen van de JSON, en het tonen van data in aparte functions te zetten. Ook heb ik er  op geprobeerd te letten dat een function niet meer dan 1 output heeft.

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


Ik had wat twijfels over of ik het opschonen van de data moet opdelen in aparte functies die ik dan kan aanroepen op de data, zo had Robert het namelijk laten zien in zijn live-coding sessie. Ik heb Robert hiernaar gevraagd, en hij zei dat er niet echt een goede of foute manier is. 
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

Helaas was het voor mij vandaag niet mogelijk om aanwezig te zijn wegens werkzaamheden rond Eindhoven centraal (wat mij uren extra reistijd hzou hebben opgeleverd). Vandaar dat ik besloot om thuis de slides van de theorie over Refactoring en Debugging door te lezen. Daarna ben ik aan de slag gegaan met het tonen van data in de DOM van mijn project (ipv het console loggen van de data). Dit is (deels) gelukt met de volgende code:

```js
showCleanedData(windRichting);

function showCleanedData(data) {

    const container = document.querySelector("ul");
    for (let i = 0; i < data.length; i++) {
        container.insertAdjacentHTML('beforeend',`<li>${data[i]}</li>`);
      }
}
```

Het probleem hiermee is echter dat het alleen de array met antwoorden van één vraag kan tonen, en niet het array van de geheel opgeschoonde data (wat ik gisteren beschreef), omdat dit een array is van objecten. Dat is dus iets waar ik komende week nog mee aan de slag kan. Ook wil ik het volgende week wat visueler maken door wat styling toe te voegen, maar hoe ik dat het beste doe moet ik nog uitzoeken...

***

### Week 2

**Maandag 1 november**

In de ochtend hadden we eerst een college van Suus over het gebruik van externe API's, daarna kregen we de opdracht om op zoek te gaan naar een externe API die we leuk of interessant vonden, om daarmee in het volgende vak (frontend-data) verder te kunnen werken met d3. Ik ben enkele verzamelingen ([lijst 1](https://mixedanalytics.com/blog/list-actually-free-open-no-auth-needed-apis/) ,  [lijst 2](https://github.com/public-apis/public-apis)) met open data APIs tegengekomen, en heb besloten om te oefenen met het fetchen en gebruiken van externe API data met een vrij simpele [API](https://v2.jokeapi.dev/) die random grappen geeft.

De code ziet er als volgt uit (het fetchen van de data spreekt voor zich):

```js
fetchData(dataset).then((data) => {
    console.log(data);
    let setup = Object.values(data)[3];
    let delivery = Object.values(data)[4];
    showSetup(setup);
    showDelivery(delivery);
});

function showSetup(data) {
    const container = document.querySelector("body");
    container.insertAdjacentHTML('beforeend', `<h2>${data}</h2>`);
}

function showDelivery(data) {
    if (data.length > 1) {
        const container = document.querySelector("body");
        container.insertAdjacentHTML('beforeend', `<p>${data}</p>`);
    }
} 

//Korte toelichting hierbij; de API bevat verschillende soorten grappen, single line grappen, en two part (setup en delivery) grappen
 
```

Om de dag af te sluiten hadden we nog een college van Deanna over hoe zij haar documentatie had opgezet toen zij Tech Track deed, en wat de voordelen zijn van een duidelijke en gestructureerde documentatie.

***

**Dinsdag 2 november**

In de ochtend hadden we vandaag een college van Joost Faber over async functions; erg informatief, vooral omdat ik een async functie gebruik om mijn data te fetchen, maar eigenlijk niet wist wat het precies doet.   
Vervolgens heb ik na een toch wel intimiderend voorbeeld van een readme/wiki te hebben gezien, (in de presentatie van Deanna gisteren) een eerste opzet gemaakt van wat ik qua documentatie allemaal wil verwerken.  

Daarna heb ik de code die ik op maandag voor de random joke API had geschreven, herschreven door het tonen van de grap niet in 2 losse functies te hebben, maar het te combineren in 1 functie die beide onderdelen afhandelt.

```js
fetchData(dataset).then((data) => {
    console.log(data);
    let setup = Object.values(data)[3];
    let delivery = Object.values(data)[4];
    showJoke(setup, delivery);
});

function showJoke(setup, delivery) {
    const container = document.querySelector("section");
    container.insertAdjacentHTML(
        'beforeend', `<h2>${setup}</h2>`
    );

    if (delivery.length > 0) {
        container.insertAdjacentHTML(
            'beforeend', `<p>${delivery}</p>`
        );

    }
};
```

'S avonds heb ik om de dag af te sluiten nog gewerkt aan het visueel maken van de opdracht uit week 1. Ik heb om de windrichtingen uit te werken afbeeldingen gebruikt van een pijl van de betreffende windrichting, en deze dezelfde naam gegeven als de data die ik ophaal. Daardoor kon ik de opgehaalde data als variabele gebruiken om de source van de image te laden, en een id (inmiddels is dit een class omdat het niet uniek hoeft te zijn) toe te wijzen waarmee ik de styling kan definiëren. 

```js
function renderWindrichtingen(data) {

    const container = document.querySelector("section:first-of-type ul");
    for (let i = 0; i < data.length; i++) {
        container.insertAdjacentHTML('beforeend', `<li><img id="${data[i]}"src="../resources/${data[i]}.png"></img></li>`);
    }
}
```

***

**Woensdag 3 november**

Vandaag ben ik aan de gang gegaan met een nieuwe API, omdat de random joke API niet veel mogelijkheden biedt om op door te werken. Gisteren had ik de Episodate API gevonden die zich richt op tv series. Deze API leek me een beter uitgangspunt voor de komende vakken, dus ben ik hiermee gaan werken.  
Met de volgende code maak ik voor elke tv show die ik terug krijg van de API een article aan in de DOM, in dit article plaats ik vervolgens de data over de show met een afbeelding.

```js
fetchData(dataset)
.then((data) => {
    data.tv_shows.forEach((obj) => {
        const showName = obj.name;
        const startDate = obj.start_date;
        const network = obj.network;
        const showImg = obj.image_thumbnail_path;

        renderShows(showName, startDate, network, showImg);
    })
})

function renderShows(name, date, network, img) {
    const container = document.querySelector("section:first-of-type");
    const article = document.createElement("article");
    container.appendChild(article); 
    article.insertAdjacentHTML('beforeend', `<h2>${name}</h2>`);  
    article.insertAdjacentHTML('beforeend', `<p>${date}</p>`);
    article.insertAdjacentHTML('beforeend', `<p>${network}</p>`);
    article.insertAdjacentHTML('beforeend', `<img src="${img}">`);
}
```
Hier heb ik ook een simpele styling op gebruikt om het er toch iets visueler uit te laten zien.

***

**Donderdag 4 november**

Aangezien vandaag om 17:00 de deadline is voor het inleveren van mijn repo, heb ik vandaag veel tijd besteed aan het vullen van mijn wiki.  
Verder heb ik code comments toegevoegd om het makkelijker te maken voor anderen om mijn code te begrijpen.  
Aan de code zelf is weinig veranderd, dus vandaag geen code snippet :)

***

**Vrijdag 5 november**

Beoordeling

***
