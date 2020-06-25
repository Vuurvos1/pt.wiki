# Context

This is a Javascript keyword that references another value. Usually, an object that resembles the current execution context, `this` refers to the global environment like the browser, or when inside a function `this` references the object calling the function.

## Default this

```js
let x = this;
console.log(x); // global window object
```

```js
function func() {
  return this;
}

console.log(func());
// logs the global window object
```

## Strict this

```js
'use strict';
function func() {
  return this;
}

console.log(func());
// logs undefined
```

## This referring to an object

```js
function funky() {
  console.log(this);
  // logs the shrimp object
}

const shrimp = {
  shape: '🦐',
  funky,
};

shrimp.funky();
```

## This in a new object

```js
function Shrimp(name) {
  this.name = name;
  console.log(this);
  // logs an object containing {name: "Shrimpy"}
}

const myShrimp = new Shrimp('Shrimpy');
```

## Sources

Fireship. (2020, March 27). What is THIS in JavaScript? in 100 seconds. Retrieved May 28, 2020, from https://www.youtube.com/watch?v=YOlr79NaAtQ

this. (2020, May 23). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
