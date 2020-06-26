# Context

The execution context inside JavaScript depends on the current environment the current code is being executed in. Every single one of these execution contexts gets its own `this` keyword. The `this` keyword points to an object that belongs to the current code that is being executed.

There are three types of execution context:

- ## Global execution context

This is the default execution context. Code that isn't inside any function is in the global execution context. The global execution context creates a global window object and sets the `this` keyword equal to this window object. Note that there only can be one global execution context.

```js
let x = this;
console.log(x); // global window object
```

- ## Functional execution context

Each time a new function is invoked a new execution context gets created for this function.

- ## Eval execution context

The code inside an eval function also gets its own execution context.

## Execution stack

The Execution stack or also known as the 'calling stack' in other programming languages. It is is used to store all the execution context created during the code execution.

When JavaScript runs your script for the first time it creates a global execution context and pushes it to the current execution stack. Once it encounters a new function it creates a new execution context for that function and pushes it to the top of the execution stack.
When the JavaScript engine first encounters your script, it creates a global execution context and pushes it to the current execution stack. Whenever the engine finds a function invocation, it creates a new execution context for that function and pushes it to the top of the stack.

JavaScript executes the function at the top of the execution stack when a function completes, it gets removed from the stack.

For example:

```js
let a = 'Hey there!';
function first() {
  console.log('Inside first function');
  second();
  console.log('Again inside first function');
}
function second() {
  console.log('Inside second function');
}
first();
console.log('Inside Global Execution Context');
```

|                               |                                         |                                          |                                         |                               |
| :---------------------------: | :-------------------------------------: | :--------------------------------------: | :-------------------------------------: | :---------------------------: |
|                               |                                         | Second() function <br> execution context |                                         |                               |
|                               | First() function <br> execution context | First() function <br> execution context  | First() function <br> execution context |                               |
| Global execution <br> context |      Global execution <br> context      |      Global execution <br> context       |      Global execution <br> context      | Global execution <br> context |

When this code gets loaded in the browser a global execution context is created and pushes it to the current execution stack. Once JavaScript encounters the `first()` function, it creates a new execution context and pushes it to the top of the stack.

Once the `second()` function is called from within the `first()` function a new execution context is created and pushed to the top of the execution stack. Once the `second()` function finishes it is removed from the execution stack.

When the `first()` function finished it also gets removed from the execution stack till only the global execution context is left. Once all code is executed JavaScript also removes the global execution context.

## Creating the execution context

Creating a context happens in 2 steps.

1. a LexicalEnvironment component is created
2. a VariableEnvironment component is created

### Lexical Environment

A lexical environment is a structure that holds an identifier-variable mapping

For example, code like this:

```js
let a = 20;
let b = 40;
function rocket() {
  console.log('🚀');
}
```

would look like this as a lexical enviroments:

```js
lexicalEnvironment = {
  a: 20,
  b: 40,
  rocket: 'reference to the rocket funtion',
};
```

### Variable Enviroment

The variable environment is also a Lexical Environment that holds binding created by variable statements within the execution context.

## This behavior

### Default this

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

### This referring to an object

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

### This is a new object

```js
function Shrimp(name) {
  this.name = name;
  console.log(this);
  // logs an object containing {name: "Shrimpy"}
}

const myShrimp = new Shrimp('Shrimpy');
```

## Sources

Arora, S. (2018, August 28). Understanding Execution Context and Execution Stack in Javascript. Bits and Pieces. https://blog.bitsrc.io/understanding-execution-context-and-execution-stack-in-javascript-1c9ea8642dd0

Fireship. (2020, March 27). What is THIS in JavaScript? in 100 seconds. Retrieved May 28, 2020, from https://www.youtube.com/watch?v=YOlr79NaAtQ

Mishra, R. (2020, April 20). Execution context, Scope chain and JavaScript internals. Medium. https://medium.com/@happymishra66/execution-context-in-javascript-319dd72e8e2c

Ogura, M. (2017, August 24). JS Demystified 04 — Execution Context. Codeburst. https://codeburst.io/js-demystified-04-execution-context-97dea52c8ac6

this. (2020, May 23). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
