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

```js
```

## Closures

A closure is a feature in JavaScript where an inner function has access to the enclosing function’s variables.

```js
function outer() {
  let x = '🚀';
  function inner() {
    let y = '🦐';
    console.log(`${x} ${y}`); //expected '🚀 🦐', space shrimp epic 👨‍🚀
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

https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

https://www.w3schools.com/js/js_scope.asp

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
