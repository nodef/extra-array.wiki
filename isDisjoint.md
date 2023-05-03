Examine if arrays have no value in common.

> Similar: [isUnique], [isDisjoint], [intersection].

<br>

```javascript
function isDisjoint(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.isDisjoint(x, [2, 5]);
// → false

xarray.isDisjoint(x, [-2, -5]);
// → true

xarray.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// → false

xarray.isDisjoint(x, [-2, -5], null, v => Math.abs(v));
// → false
```

<br>
<br>


## References

- [Data.Set.disjoint() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint() : Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)


[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-array/wiki/isDisjoint
