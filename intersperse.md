Places a separator between every value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
array.intersperse(x, v);
// x: an array
// v: separator
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.intersperse(x, 10);
// [ 1, 10, 2, 10, 3 ]

var x = [1, 2, 3, 4];
array.intersperse(x, 10);
// [ 1, 10, 2, 10, 3, 10, 4 ]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)

[:running:]: https://npm.runkit.com/@extra-array/intersperse
[:package:]: https://www.npmjs.com/package/@extra-array/intersperse
[:moon:]: https://www.npmjs.com/package/@extra-array/intersperse.min
[:ledger:]: https://unpkg.com/@extra-array/intersperse/
[interleave]: https://github.com/nodef/extra-array/wiki/interleave
[intermix]: https://github.com/nodef/extra-array/wiki/intermix
[interpolate]: https://github.com/nodef/extra-array/wiki/interpolate
[intersperse]: https://github.com/nodef/extra-array/wiki/intersperse
[:vhs:]: https://asciinema.org/a/332073
