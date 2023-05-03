Segregate values by test result.

> Alternatives: [partition], [partitionEach].<br>
> Similar: [count], [partition].

<br>

```javascript
function partition(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.partition(x, v => v % 2 == 0);
// → [ [ 2, 4 ], [ 1, 3 ] ]

var x = [1, 2, 3, 4, 5];
xarray.partition(x, v => v % 2 == 1);
// → [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

<br>
<br>


## References

- [Data.List.partition() : Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partition]: https://github.com/nodef/extra-array/wiki/partition
[partitionEach]: https://github.com/nodef/extra-array/wiki/partitionEach
[count]: https://github.com/nodef/extra-array/wiki/count
