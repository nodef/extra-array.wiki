Remove value at index.

> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function remove$(x, i)
// x: an array (updated)
// i: index
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.remove$(x, 2);
// → [ 1, 2, 4, 5 ]

x;
// → [ 1, 2, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)


[remove]: https://github.com/nodef/extra-array/wiki/remove
[remove$]: https://github.com/nodef/extra-array/wiki/remove$
[get]: https://github.com/nodef/extra-array/wiki/get
[set]: https://github.com/nodef/extra-array/wiki/set
[removePath$]: https://github.com/nodef/extra-array/wiki/removePath$
