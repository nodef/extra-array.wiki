Removes or replaces existing values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [default], [update].

```javascript
array.splice$(x, i, [n], ...vs);
// x:  an array (updated)
// i:  remove index
// n:  number of values to remove (rest)
// vs: values to insert
```

```javascript
const array = require('extra-array');


var x = [1, 2, 3, 4, 5];
array.splice(x, 2);
// [ 1, 2 ]

x;
// [ 1, 2 ]

var x = [1, 2, 3, 4, 5];
array.splice(x, 2, 2);
// [ 1, 2, 5 ]

var x = [1, 2, 3, 4, 5];
array.splice(x, 2, 2, 30, 40);
// [ 1, 2, 30, 40, 5 ]
```

### references

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-array/wiki/splice
[update]: https://github.com/nodef/extra-array/wiki/splice$
[:running:]: https://npm.runkit.com/@extra-array/splice-update
[:package:]: https://www.npmjs.com/package/@extra-array/splice-update
[:moon:]: https://www.npmjs.com/package/@extra-array/splice-update.min
[:vhs:]: https://asciinema.org/a/319431
[:ledger:]: https://unpkg.com/@extra-array/splice-update/
