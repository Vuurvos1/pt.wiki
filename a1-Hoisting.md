# Hoisting

Hoisting is one of the default JavaScript behaviors. Hoisting moves all declarations to the top of the current scope before execution. This gives us the advantage of not having to worry about declaring our functions and variables before we access them.
For example, we can call a function before it is declared:

```js
logShrimp('Hi there');

function logShrimp(str) {
  console.log(`${str} 🍤`);
}
```

Hoisting only work in its own scope so:

```js
var a;

function hoist() {
  a = '🦀';
  var b = '🚀';
}

hoist();

console.log(a); // logs 🦀
console.lob(b); // b is not defined
```

as you can see b doesn't get hoisted to the global scope so it can't be logged

## Variables

### Var

variables initialized using `var` will get hoisted

```js
shrimp = '🦐';
console.log(shrimp); // logs '🦐'
var shrimp;
```

note that only the initialization of a variable gets hoisted so the next block of code won't work

```js
console.log(shrimp); // logs undefined
var shrimp = '🦐';
```

### let and const

If we try to do the same thing with `let` or `const` as var we will get an error, this is because let and const don't get hoisted.

```js
shrimp = '🦐';
console.log(shrimp); // Cannot access 'shrimp' before initialization
let shrimp;
```

This will work because `shrimp` is defined before it is used.

```js
let shrimp;
shrimp = '🦐';
console.log(shrimp); // logs '🦐'
```

To avoid any confusion with hoisting and variables being undefined or not declared it is best practice to define your variables at the top of the scope.

## Functions

Functions also get hoisted like vars, so the next piece of code

```js
logShrimp('Hi there');

function logShrimp(str) {
  console.log(`${str} 🍤`);
}
```

will run like the following block of code

```js
function logShrimp(str) {
  console.log(`${str} 🍤`);
}

logShrimp('Hi there');
```

## Sources

Geeks for Geeks. (2020, January 8). JavaScript | Hoisting. GeeksforGeeks. https://www.geeksforgeeks.org/javascript-hoisting/

MDN. (2020, March 27). Hoisting. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting

Sandhu, S. (2020, June 5). What is Hoisting in JavaScript? - JavaScript In Plain English. Medium. https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

Waiko, M. (2017, January 18). Understanding Hoisting in JavaScript. Scotch. https://scotch.io/tutorials/understanding-hoisting-in-javascript
