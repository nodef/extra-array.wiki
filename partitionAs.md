Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

```javascript
array.partitionAs(x, [fm]);
// x:  an array
// fm: map function (v, i, x)
// --> Map {key => values}
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.partitionAs(x, v => v % 2 == 0);
// Map(2) { false => [ 1, 3 ], true => [ 2, 4 ] }

var x = [1, 2, 3, 4, 5];
array.partitionAs(x, v => v % 3);
// Map(3) { 1 => [ 1, 4 ], 2 => [ 2, 5 ], 0 => [ 3 ] }
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)
- [Array.groupBy: sugarjs](https://sugarjs.com/docs/#/Array/groupBy)

[:running:]: https://npm.runkit.com/@extra-array/partition-on
[:package:]: https://www.npmjs.com/package/@extra-array/partition-on
[:moon:]: https://www.npmjs.com/package/@extra-array/partition-on.min
[:running:]: https://npm.runkit.com/@extra-array/partition-as
[:package:]: https://www.npmjs.com/package/@extra-array/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-array/partition-as.min
[:ledger:]: https://unpkg.com/@extra-array/partition-as/
[partition]: https://github.com/nodef/extra-array/wiki/partition
[partitionAs]: https://github.com/nodef/extra-array/wiki/partitionAs
[group]: https://github.com/nodef/extra-array/wiki/group
[:vhs:]: https://asciinema.org/a/332103
[count]: https://github.com/nodef/extra-array/wiki/count
