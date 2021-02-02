Removes or replaces existing values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [splice], [splice$].

<br>

```javascript
array.splice(x, i, [n], ...vs);
// x:  an array
// i:  remove index
// n:  number of values to remove (rest)
// vs: values to insert
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.splice(x, 2);
// [ 1, 2 ]

array.splice(x, 2, 2);
// [ 1, 2, 5 ]

array.splice(x, 2, 2, 30, 40);
// [ 1, 2, 30, 40, 5 ]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [Array.removeAt: sugarjs](https://sugarjs.com/docs/#/Array/removeAt)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-array/splice
[:package:]: https://www.npmjs.com/package/@extra-array/splice
[:moon:]: https://www.npmjs.com/package/@extra-array/splice.min
[:ledger:]: https://unpkg.com/@extra-array/splice/
[splice]: https://github.com/nodef/extra-array/wiki/splice
[splice$]: https://github.com/nodef/extra-array/wiki/splice$
[:vhs:]: https://asciinema.org/a/332136
