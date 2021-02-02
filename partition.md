Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
array.partition(x, ft);
// x:  an array
// ft: test function (v, i, x)
// --> [satisfies, doesnt]
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4];
array.partition(x, v => v % 2 == 0);
// [ [ 2, 4 ], [ 1, 3 ] ]

var x = [1, 2, 3, 4, 5];
array.partition(x, v => v % 2 == 1);
// [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[:running:]: https://npm.runkit.com/@extra-array/partition
[:package:]: https://www.npmjs.com/package/@extra-array/partition
[:moon:]: https://www.npmjs.com/package/@extra-array/partition.min
[:ledger:]: https://unpkg.com/@extra-array/partition/
[partition]: https://github.com/nodef/extra-array/wiki/partition
[partitionAs]: https://github.com/nodef/extra-array/wiki/partitionAs
[group]: https://github.com/nodef/extra-array/wiki/group
[:vhs:]: https://asciinema.org/a/332102
[count]: https://github.com/nodef/extra-array/wiki/count
