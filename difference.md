Obtain values not present in another array.

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function difference(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
var y = [2, 4];
xarray.difference(x, y);
// → [ 1, 3, 5 ]

var y = [-2, -4];
xarray.difference(x, y);
// → [ 1, 2, 3, 4, 5 ]

xarray.difference(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, 3, 5 ]

xarray.difference(x, y, null, v => Math.abs(v));
// → [ 1, 3, 5 ]
```

<br>
<br>


## References

- [Data.List.\\ : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference() : Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference() : Lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy() : Lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith() : Lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove() : Sugar.js](https://sugarjs.com/docs/#/Array/remove)


[union]: https://github.com/nodef/extra-array/wiki/union
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[difference]: https://github.com/nodef/extra-array/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-array/wiki/symmetricDifference
