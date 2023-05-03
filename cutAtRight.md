Break array after given indices.

> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
function cutAtRight(x, is)
// x:  an array
// is: split indices (sorted)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.cutAtRight(x, [1, 3]);
// → [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

xarray.cutAtRight(x, [0, 4]);
// → [ [ 1 ], [ 2, 3, 4, 5 ], [] ]
```

<br>
<br>


## References

- [Data.List.splitAt() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split() : Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)


[cut]: https://github.com/nodef/extra-array/wiki/cut
[cutRight]: https://github.com/nodef/extra-array/wiki/cutRight
[cutAt]: https://github.com/nodef/extra-array/wiki/cutAt
[cutAtRight]: https://github.com/nodef/extra-array/wiki/cutAtRight
[split]: https://github.com/nodef/extra-array/wiki/split
[group]: https://github.com/nodef/extra-array/wiki/group
