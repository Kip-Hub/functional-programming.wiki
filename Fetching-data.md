Het ophalen van data uit een lokaal bestand of een externe API kan op verschillende manieren gedaan worden. hieronder zijn enkele manieren beschreven:

## XMLHttpRequest

## Fetch()

```js
fetch('http://example.com/movies.json')
  .then(response => response.json())
  .then(data => console.log(data));

```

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

**Course**

Lecture by Joost Faber   
Joost's demo code on [github](https://github.com/joostf/async-demo)

**Docs**

[Mozilla developer - Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)  
[Mozilla developer - XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
