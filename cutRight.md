Breaks array after given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [cut], [cutRight].<br>
> Similar: [cut], [split].

```javascript
array.cutRight(x, is);
// x:  an array
// is: split indices (sorted)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.cutRight(x, [1, 3]);
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

array.cutRight(x, [0, 4]);
// [ [ 1 ], [ 2, 3, 4, 5 ], [] ]
```

### references

- [Data.List.splitAt: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)

[:running:]: https://npm.runkit.com/@extra-array/cut-right
[:package:]: https://www.npmjs.com/package/@extra-array/cut-right
[:moon:]: https://www.npmjs.com/package/@extra-array/cut-right.min
[:vhs:]: https://asciinema.org/a/319344
[:ledger:]: https://unpkg.com/@extra-array/cut-right/
[cut]: https://github.com/nodef/extra-array/wiki/cut
[cutRight]: https://github.com/nodef/extra-array/wiki/cutRight
[split]: https://github.com/nodef/extra-array/wiki/split
