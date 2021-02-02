Breaks array after given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
array.cutAtRight(x, is);
// x:  an array
// is: split indices (sorted)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.cutAtRight(x, [1, 3]);
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

array.cutAtRight(x, [0, 4]);
// [ [ 1 ], [ 2, 3, 4, 5 ], [] ]
```

<br>
<br>


## References

- [Data.List.splitAt: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)

[:vhs:]: https://asciinema.org/a/339732
[:running:]: https://npm.runkit.com/@extra-array/cut-at-right
[:package:]: https://www.npmjs.com/package/@extra-array/cut-at-right
[:moon:]: https://www.npmjs.com/package/@extra-array/cut-at-right.min
[:ledger:]: https://unpkg.com/@extra-array/cut-at-right/
[cut]: https://github.com/nodef/extra-array/wiki/cut
[cutRight]: https://github.com/nodef/extra-array/wiki/cutRight
[cutAt]: https://github.com/nodef/extra-array/wiki/cutAt
[cutAtRight]: https://github.com/nodef/extra-array/wiki/cutAtRight
[split]: https://github.com/nodef/extra-array/wiki/split
[group]: https://github.com/nodef/extra-array/wiki/group
