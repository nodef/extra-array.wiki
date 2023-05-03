Obtain values present in both arrays.

> Similar: [union], [intersection], [difference], [symmetricDifference].<br>
> Similar: [isUnique], [isDisjoint], [intersection].

<br>

```javascript
function intersection(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
xarray.intersection(x, y);
// → [ 2, 3 ]

var y = [-2, -3, -5];
xarray.intersection(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 2, 3 ]

xarray.intersection(x, y, null, v => Math.abs(v));
// → [ 2, 3 ]
```

<br>
<br>


## References

- [Data.Set.intersection() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection() : Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection() : Lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy() : Lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith() : Lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect() : Sugar.js](https://sugarjs.com/docs/#/Array/intersect)


[union]: https://github.com/nodef/extra-array/wiki/union
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[difference]: https://github.com/nodef/extra-array/wiki/difference
[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-array/wiki/isDisjoint
[symmetricDifference]: https://github.com/nodef/extra-array/wiki/symmetricDifference
