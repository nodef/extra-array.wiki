Discards last n values only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
array.dropRight(x, [n]);
// x: an array
// n: number of values (1)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.dropRight(x, 2);
// [ 1, 2, 3 ]

array.dropRight(x, 3);
// [ 1, 2 ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[:vhs:]: https://asciinema.org/a/339737
[:running:]: https://npm.runkit.com/@extra-array/drop-right
[:package:]: https://www.npmjs.com/package/@extra-array/drop-right
[:moon:]: https://www.npmjs.com/package/@extra-array/drop-right.min
[:ledger:]: https://unpkg.com/@extra-array/drop-right/
[drop]: https://github.com/nodef/extra-array/wiki/drop
[dropRight]: https://github.com/nodef/extra-array/wiki/dropRight
[dropWhile]: https://github.com/nodef/extra-array/wiki/dropWhile
[dropWhileRight]: https://github.com/nodef/extra-array/wiki/dropWhileRight
[take]: https://github.com/nodef/extra-array/wiki/take
