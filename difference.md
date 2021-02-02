Gives values of array not present in another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
array.difference(x, y, [fc], [fm]);
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
var y = [2, 4];
array.difference(x, y);
// [ 1, 3, 5 ]

var y = [-2, -4];
array.difference(x, y);
// [ 1, 2, 3, 4, 5 ]

array.difference(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, 3, 5 ]

array.difference(x, y, null, v => Math.abs(v));
// [ 1, 3, 5 ]
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-array/difference
[:package:]: https://www.npmjs.com/package/@extra-array/difference
[:moon:]: https://www.npmjs.com/package/@extra-array/difference.min
[:ledger:]: https://unpkg.com/@extra-array/difference/
[union]: https://github.com/nodef/extra-array/wiki/union
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[difference]: https://github.com/nodef/extra-array/wiki/difference
[unique]: https://github.com/nodef/extra-array/wiki/unique
[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-array/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/332038
[symmetricDifference]: https://github.com/nodef/extra-array/wiki/symmetricDifference
