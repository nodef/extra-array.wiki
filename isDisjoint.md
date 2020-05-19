Checks if arrays have no value in common. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [unique], [isUnique], [isDisjoint].

```javascript
array.isDisjoint(x, y, [fc], [fm]);
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isDisjoint(x, [2, 5]);
// false

array.isDisjoint(x, [-2, -5]);
// true

array.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// false

array.isDisjoint(x, [-2, -5], null, v => Math.abs(v));
// false
```

### references

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[compare]: https://github.com/nodef/extra-array/wiki/isDisjoint
[map]: https://github.com/nodef/extra-array/wiki/isDisjointOn
[:running:]: https://npm.runkit.com/@extra-array/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-array/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-array/is-disjoint.min
[:vhs:]: https://asciinema.org/a/319372
[:ledger:]: https://unpkg.com/@extra-array/is-disjoint/
[union]: https://github.com/nodef/extra-array/wiki/union
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[difference]: https://github.com/nodef/extra-array/wiki/difference
[unique]: https://github.com/nodef/extra-array/wiki/unique
[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-array/wiki/isDisjoint
