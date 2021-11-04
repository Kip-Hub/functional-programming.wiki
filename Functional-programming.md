## Wat is functional programming?

Functional Programming is net als object georiënteerd een 'programmeer paradigma' en beschrijft eigenlijk simpelweg een manier van programmeren.
Het idee van functional programming is dat je je code opbouwt, en structureert door het gebruik van functies. Deze functies krijgen een input in de vorm van arguments, en returned een output aan de hand van de gegeven input.

### Pure functions

Een pure functie is een functie die als dezelfde input gegeven wordt, hij altijd dezelfde output zal geven. Ook mag de functie geen 'side-effects' hebben. Dit betekent dat een functie geen aanpassingen mag doen aan een variabele buiten zijn eigen scope.

```js
// Pure function
function calculate( price ) {
    return price * 1.5;
}

// Impure function
let l = 1.2;
function calculate( productPrice ) {
    return productPrice * l;
}
```

### Higher order functions

Binnen functional programming bestaat er iets genaamd higher order functions.
Een higher order function is een functie die in plaats van een variabele, een andere functie als argument mee krijgt.

```js
function greaterThan(n) {
   return x => x > n;
}let greaterThanTwo = greaterThan(2);console.log(greaterThanTwo(5));
```


### Sources

[What is functional programming](https://blog.bitsrc.io/functional-programming-in-javascript-how-and-why-94e7a97343b)
[Functional programming in JS](https://www.telerik.com/blogs/functional-programming-javascript)
