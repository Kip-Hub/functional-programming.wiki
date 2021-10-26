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