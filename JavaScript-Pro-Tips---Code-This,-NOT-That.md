[https://youtu.be/Mus_vwhTCq0

<details>
<summary>Console.log()</summary>

</details>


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

</details>