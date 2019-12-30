[https://youtu.be/Mus_vwhTCq0

<details>
<summary>Console.log()</summary>

<details>
<summary>Template literals</summary>

```js
output += `<li>${post.title}</li>`;
```

</details>

<details>
<summary>forEach</summary>

```js
const posts = [
  { title: 'Post One', body: 'This is post one' },
  { title: 'Post Two', body: 'This is post two' }
];

posts.forEach( (post, index) => {
    output += `<li>${post.title}</li>`;
});
```

You can also use it in an arrow-function.
```js
const functionName = async (arguments) => {
  // Do something asynchronous
}
```

</details>

There is no await statement after the return keyword, because the return value of an async function is implicitly wrapped in Promise.resolve.

https://zellwk.com/blog/async-await/

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
</details>