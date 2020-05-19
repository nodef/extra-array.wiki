Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [map], [map$].<br>
> Similar: [map], [filter], [reduce], [accumulate].

```javascript
array.map$(x, fn, [ths]);
// x:   an array (updated)
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.map$(x, v => v * 2);
// [ 2, 4, 6, 8 ]

x;
// [ 2, 4, 6, 8 ]
```

### references

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)

[:running:]: https://npm.runkit.com/@extra-array/map-update
[:package:]: https://www.npmjs.com/package/@extra-array/map-update
[:moon:]: https://www.npmjs.com/package/@extra-array/map-update.min
[:vhs:]: https://asciinema.org/a/319391
[:ledger:]: https://unpkg.com/@extra-array/map-update/
[map]: https://github.com/nodef/extra-array/wiki/map
[map$]: https://github.com/nodef/extra-array/wiki/map$
[filter]: https://github.com/nodef/extra-array/wiki/filter
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[accumulate]: https://github.com/nodef/extra-array/wiki/accumulate
