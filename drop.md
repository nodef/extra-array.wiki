Drops given number of values from array. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [takeWhile].<br>
> Similar: [take], [drop].

```javascript
array.drop(x, [n]);
// x: an array
// n: number of values
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.drop(x, 2);
// [ 3, 4, 5 ]

array.drop(x, 3);
// [ 4, 5 ]
```

### references

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[take]: https://github.com/nodef/extra-array/wiki/take
[takeWhile]: https://github.com/nodef/extra-array/wiki/takeWhile
[drop]: https://github.com/nodef/extra-array/wiki/drop
[:running:]: https://npm.runkit.com/@extra-array/drop
[:vhs:]: https://asciinema.org/a/331732
[:package:]: https://www.npmjs.com/package/@extra-array/drop
[:moon:]: https://www.npmjs.com/package/@extra-array/drop.min
[:ledger:]: https://unpkg.com/@extra-array/drop/
