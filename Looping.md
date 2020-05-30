# Looping code

## For Loops

### Defealt for loop

```js
const arr = ['🦐', '🔥', '🍤'];

for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
  // logs 🦐, 🔥 and 🍤
}
```

### For in

```js
const arr = ['🦐', '🔥', '🍤'];

for (let i  in arr) {
  console.log(i);
  // logs 0, 1, 2
```

### For of

```js
const arr = ['🦐', '🔥', '🍤'];

for (let i of arr) {
  console.log(arr[i]);
  // logs 🦐, 🔥 and 🍤
```

## While loops

### while loop

```js
let n = 0;
while (n < 3) {
  n++;
}
```

### do while loop

```js
let i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);
```

## sources

Mozilla Developer Network. (2020, January 30). Loops and iteration. Retrieved May 29, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration
