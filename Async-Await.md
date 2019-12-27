Javascript async and await in loops.
https://www.freecodecamp.org/news/javascript-async-and-await-in-loops-30ecc5fb3939/

<details>
<summary>Asynchronous function</summary>

Contains the async keyword. 

```js
async function functionName (arguments) {
  // Do something asynchronous
}
```

You can also use it in an arrow-function.
```js
const functionName = async (arguments) => {
  // Do something asynchronous
}
```

There is no await statement after the return keyword, because the return value of an async function is implicitly wrapped in Promise.resolve.

https://zellwk.com/blog/async-await/

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
</details>

<details>
<summary>Promise</summary>

An object that will return a value in future.

```js
jeffBuysCake('black forest')
  .then(partyAsPlanned)
  .catch(buyCakeYourself) // Grumble Grumble... #*$%
```

https://zellwk.com/blog/js-promises/
</details>

<details>
<summary>Callback</summary>

A function passed to another function, as an argument to be executed later.

```js
const button = document.querySelector('button')

button.addEventListener('click', function(e) {
  // Adds clicked class to button
  this.classList.add('clicked')
})
```

https://zellwk.com/blog/callbacks/
</details>

<details>
<summary>ES6 Arrow functions</summary>

A shorthand to make anonymous functions.

```js
// ES6 way
let moreThan20 = array.filter(num => num > 20)

// ES5 way
var moreThan20 = array.filter(function (num) {
  return num > 20
})
```

https://zellwk.com/blog/es6/#arrow-functions
</details>