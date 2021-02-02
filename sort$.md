Arranges values in an order. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [sort], [sort$].<br>
> Similar: [sort], [merge].

<br>

```javascript
array.sort$(x, [fc], [fm]);
// x:  an array (updated)
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> x
```

```javascript
const array = require("extra-array");

var x = [-2, -3, 1, 4];
array.sort$(x);
// [ -3, -2, 1, 4 ] (compares numbers)

x;
// [ -3, -2, 1, 4 ]

var x = [-2, -3, 1, 4];
array.sort$(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -2, -3, 4 ]

var x = [-2, -3, 1, 4];
array.sort$(x, null, v => Math.abs(v));
// [ 1, -2, -3, 4 ]
```

<br>
<br>


## References

- [Data.Sort.sortBy: Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortBy)
- [Array.prototype.sort: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Array.sortBy: sugarjs](https://sugarjs.com/docs/#/Array/sortBy)

[:running:]: https://npm.runkit.com/@extra-array/sort-update
[:package:]: https://www.npmjs.com/package/@extra-array/sort-update
[:moon:]: https://www.npmjs.com/package/@extra-array/sort-update.min
[:ledger:]: https://unpkg.com/@extra-array/sort-update/
[sort]: https://github.com/nodef/extra-array/wiki/sort
[sort$]: https://github.com/nodef/extra-array/wiki/sort$
[merge]: https://github.com/nodef/extra-array/wiki/merge
[:vhs:]: https://asciinema.org/a/332133
