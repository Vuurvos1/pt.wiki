## Scopes

There are 2 types of scopes in Javascript, the global scope and local scope.

```js
function friedShrimp() {
  let shrimp = '🍤';
}

friedShrimp();
console.log(shrimp);
// shrimp is not defined
```

```js
let shrimp = '🦐';

function friedShrimp() {
  if (shrimp === '🦐') {
    shrimp = '🍤'; // fries the global shrimp
  }
  console.log(shrimp);
}

friedShrimp();
```

As you can see in the examples above, if you create a variable inside of a function it can't be read outside of this function so it is in a local scope.
If the variable is declared outside of a function it will excist in the global scope and can be used outside and inside a function.

## Context

This is a Javascript keyword that refrences another value. Usually an object that resembles the current excution context.
This referst to the global enviroment like the browser or when inside a function it refrences the object calling the funtion

### Defealt this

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

### Strict this

```js
'use strict';
function func() {
  return this;
}

console.log(func());
// logs undefined
```

### This refering to an object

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

### This in a new object

```js
function Shrimp(name) {
  this.name = name;
  console.log(this);
  // logs an object containing {name: "Shrimpy"}
}

const myShrimp = new Shrimp('Shrimpy');
```

## Closures

A closure is a feature in JavaScript where an inner function has access to the enclosing function’s variables.

```js
function outer() {
  let x = '🚀';
  function inner() {
    let y = '🦐';
    console.log(`${x} ${y}`); //expected '🚀 🦐', epic space shrimp 👨‍🚀
  }
  return inner();
}

outer();
```

In the example above we have 2 functions: `outer` and `inner`. The inner funtion will have acces to the variables of the function it lives in because of closure. How it works:

1. `x` is created and is assigned '🚀'
2. `return inner()` starts the function `inner()`
3. `y` is created and is assigned '🦐'
4. `x` and `y` get combinned and logged to the console

## Hoisting

Hoisting is a Javascript behavior

```js
shrimp = '🦐';
console.log(shrimp); // logs '🦐'
var shrimp;
```

As you can see in the example above you can assign '🦐' to the shrimp variable before the variable is created. This is because `var shrimp` gets hoisted to the top of the document. This works the same with functions but not with `let` and `const`.

## Sources

Closures. (2020, May 16). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Fireship. (2020, March 27). What is THIS in JavaScript? in 100 seconds. Retrieved May 28, 2020, from https://www.youtube.com/watch?v=YOlr79NaAtQ

JavaScript Scope. (n.d.). Retrieved May 28, 2020, from https://www.w3schools.com/js/js_scope.asp

Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. Retrieved May 28, 2020, from http://ryanmorr.com/understanding-scope-and-context-in-javascript/

Ram, P. (2019, August 29). A simple guide to help you understand closures in JavaScript. Retrieved May 28, 2020, from https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

this. (2020, May 23). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
