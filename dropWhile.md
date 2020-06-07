Drops values till a test passes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [drop], [dropWhile].<br>
> Similar: [take], [drop].

```javascript
array.dropWhile(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.dropWhile(x, v => v < 3);
// [ 3, 4, 5 ]

array.dropWhile(x, v => v < 4);
// [ 4, 5 ]
```

### references

- [Data.List.dropWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:dropWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.dropWhile: lodash](https://lodash.com/docs/4.17.15#dropWhile)

[drop]: https://github.com/nodef/extra-array/wiki/drop
[dropWhile]: https://github.com/nodef/extra-array/wiki/dropWhile
[take]: https://github.com/nodef/extra-array/wiki/take
[:running:]: https://npm.runkit.com/@extra-array/drop-while
[:package:]: https://www.npmjs.com/package/@extra-array/drop-while
[:moon:]: https://www.npmjs.com/package/@extra-array/drop-while.min
[:ledger:]: https://unpkg.com/@extra-array/drop-while/
[:vhs:]: https://asciinema.org/a/332040
