# Scopes

A scope defines what JavaScript variables have access to. There are 2 types of scopes in Javascript, the global and local scope.

## Global scope

If a variable is declared outside of any curly brackets it exists in the global scope

```js
const shrimp = '🦀'; // declared globaly

function funky() {
  // has acces to the global scope
  console.log(shrimp); // logs 🦀
}

console.log(shrimp); // logs 🦀

funky();
```

Although you can declare variables in the global scope it isn't always recommended because it can cause naming collisions, for example, you can't do this:

```js
let x = '🦐'; // x is set to '🦐'
let x = '🍤'; // 'x' has already been declared
```

or when using var you overwrite the variable which might be even less desirable.

```js
var x = '🦐'; // x is set to '🦐'
var x = '🍤'; // x is set to '🍤'
console.log(x); // logs '🍤'
```

## Local scope

Variables that can only be used in specific parts of the code are considered local scope, there are two types of local scope the function scope and block scope

### Function scope

When you declare a variable inside a function it will only be accessible inside this function so it exists in the function scope

```js
function friedShrimp() {
  const shrimp = '🍤';
}

friedShrimp();
console.log(shrimp); // shrimp is not defined
```

### Block scope

When you declare a variable between a set of curly braces it will only be accessible inside these curly braces.

```js
{
  const rocket = '🚀';
  console.log(rocket);
}

console.log(rocket); // rocket is not defined
```

Also, take a look at [closures](https://github.com/Vuurvos1/projectTech/wiki/a1-Closures) because they go hand in hand with scopes

## Sources

JavaScript Scope. (n.d.). Retrieved May 28, 2020, from https://www.w3schools.com/js/js_scope.asp

Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. Retrieved May 28, 2020, from http://ryanmorr.com/understanding-scope-and-context-in-javascript/
