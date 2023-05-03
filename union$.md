Obtain values present in any array!

> Alternatives: [union], [union$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function union$(x, y, fc, fm)
// x:  an array (updated!)
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
xarray.union$(x, y);
// → [ 1, 2, 3, 4, 5 ]

x;
// → [ 1, 2, 3, 4, 5 ]

var x = [1, 2, 3, 4];
var y = [-2, -3, -5];
xarray.union$(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, 2, 3, 4, -5 ]

var x = [1, 2, 3, 4];
xarray.union$(x, y, null, v => Math.abs(v));
// → [ 1, 2, 3, 4, -5 ]
```

<br>
<br>


## References

- [Data.Set.union() : Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union() : Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union() : Lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy() : Lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith() : Lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union() : Sugar.js](https://sugarjs.com/docs/#/Array/union)


[union]: https://github.com/nodef/extra-array/wiki/union
[union$]: https://github.com/nodef/extra-array/wiki/union$
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
[difference]: https://github.com/nodef/extra-array/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-array/wiki/symmetricDifference
