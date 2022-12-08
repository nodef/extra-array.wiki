Segregate values by similarity.

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
function partitionAs(x, fm)
// x:  an array
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.partitionAs(x, v => v % 2 == 0);
// → Map(2) { false => [ 1, 3 ], true => [ 2, 4 ] }

var x = [1, 2, 3, 4, 5];
xarray.partitionAs(x, v => v % 3);
// → Map(3) { 1 => [ 1, 4 ], 2 => [ 2, 5 ], 0 => [ 3 ] }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)
- [Array.groupBy: sugarjs](https://sugarjs.com/docs/#/Array/groupBy)


[partition]: https://github.com/nodef/extra-array/wiki/partition
[partitionAs]: https://github.com/nodef/extra-array/wiki/partitionAs
[count]: https://github.com/nodef/extra-array/wiki/count
