Gives values present in both arrays. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
array.intersection(x, y, [fc], [fm]);
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
array.intersection(x, y);
// [ 2, 3 ]

var y = [-2, -3, -5];
array.intersection(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// [ 2, 3 ]

array.intersection(x, y, null, v => Math.abs(v));
// [ 2, 3 ]
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)

[compare]: https://github.com/nodef/extra-array/wiki/intersection
[map]: https://github.com/nodef/extra-array/wiki/intersectionOn
[:running:]: https://npm.runkit.com/@extra-array/intersection
[:package:]: https://www.npmjs.com/package/@extra-array/intersection
[:moon:]: https://www.npmjs.com/package/@extra-array/intersection.min
[:vhs:]: https://asciinema.org/a/319370
[:ledger:]: https://unpkg.com/@extra-array/intersection/
