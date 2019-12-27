<details>
<summary></summary>
</details>

<details>
<summary></summary>
</details>

<details>
<summary></summary>
</details>

<details>
<summary>callbacks</summary>

A callback is a function passed to another function, as an argument to be executed later.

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