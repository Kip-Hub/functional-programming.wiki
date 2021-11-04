Het ophalen van data uit een lokaal bestand of een externe API kan op verschillende manieren gedaan worden. hieronder zijn enkele manieren beschreven:

## Fetch

```js
fetch('http://example.com/movies.json')
  .then(response => response.json())
  .then(data => console.log(data));

```

Fetch is eigenlijk een versimpelde en nieuwere versie van XMLHttpRequest.

Ik heb gekozen om Fetch te gebruiken omdat ik de code zoals die hierboven staat erg leesbaar vind. Ondanks dat het eigenlijk een soort van promise is (wat ik een vrij ingewikkeld begrip vind), vind ik het makkelijk te lezen wat er precies gebeurd in de code.

***

## XMLHttpRequest

```js
function reqListener () {
  console.log(this.responseText);
}

var oReq = new XMLHttpRequest();
oReq.addEventListener("load", reqListener);
oReq.open("GET", "http://www.example.org/example.txt");
oReq.send();

```



### Sources

**Docs**

[Mozilla developer - Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)  
[Mozilla developer - XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
