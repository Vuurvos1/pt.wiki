# Closures

A closure is a feature in JavaScript where an inner function has access to the enclosing function’s variables. A closure is created whenever you create a function within another function.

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

In the example above we have 2 functions: `outer` and `inner`. The inner function will have access to the variables of the outer function. How it works:

1. `x` is created and is assigned '🚀'
2. `return inner()` starts the function `inner()`
3. `y` is created and is assigned '🦐'
4. `x` and `y` get combined and logged to the console

You could see this as a one-way mirror where you can only see from the most inner function to the most outer function. Variables can be read in this direction but not in the other direction. As seen in the example above the **inner** function can read the `x` and `y` variables, where the **outer** function can only have access to the `x` variable.

Also take a look at [scopes](https://github.com/Vuurvos1/projectTech/wiki/a1-scopes) because they go hand in hand with closures

## Sources

Closures. (2020, May 16). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

Liew, Z. (2019, January 16). JavaScript Scope and Closures. CSS Tricks. https://css-tricks.com/javascript-scope-closures/

Ram, P. (2019, August 29). A simple guide to help you understand closures in JavaScript. Retrieved May 28, 2020, from https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
