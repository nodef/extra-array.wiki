Removes value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
array.remove$(x, i);
// x: an array (updated)
// i: index
// --> x
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.remove$(x, 2);
// [ 1, 2, 4, 5 ]

x;
// [ 1, 2, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:vhs:]: https://asciinema.org/a/339804
[:running:]: https://npm.runkit.com/@extra-array/remove-update
[:package:]: https://www.npmjs.com/package/@extra-array/remove-update
[:moon:]: https://www.npmjs.com/package/@extra-array/remove-update.min
[:ledger:]: https://unpkg.com/@extra-array/remove-update/
[remove]: https://github.com/nodef/extra-array/wiki/remove
[remove$]: https://github.com/nodef/extra-array/wiki/remove$
[get]: https://github.com/nodef/extra-array/wiki/get
[set]: https://github.com/nodef/extra-array/wiki/set
[removePath$]: https://github.com/nodef/extra-array/wiki/removePath$
