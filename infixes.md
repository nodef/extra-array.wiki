Lists all possible infixes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [infix], [infixes], [hasInfix], [searchInfix].

<br>

```javascript
array.infixes(x, [n]);
// x: an array
// n: number of values (-1 => any)
```

```javascript
const array = require("extra-array");

[...array.infixes([1, 2])];
// [ [], [ 1 ], [ 1, 2 ], [ 2 ] ]

[...array.infixes([1, 2, 3])];
// [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ], [ 2 ], [ 2, 3 ], [ 3 ] ]
```

<br>
<br>


## References

- [Data.List.infixes: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:infixes)

[:running:]: https://npm.runkit.com/@extra-array/infixes
[:package:]: https://www.npmjs.com/package/@extra-array/infixes
[:moon:]: https://www.npmjs.com/package/@extra-array/infixes.min
[infix]: https://github.com/nodef/extra-array/wiki/infix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[:ledger:]: https://unpkg.com/@extra-array/infixes/
[:vhs:]: https://asciinema.org/a/332067
[searchInfix]: https://github.com/nodef/extra-array/wiki/searchInfix
