Generates array from given number range. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromRange], [fromApply].

```javascript
array.fromRange(v, [s], [V]);
// v: start number
// s: step size (1)
// V: end number, excluding (v)
```

```javascript
const array = require('extra-array');

array.fromRange(0, 1, 4);
// [ 0, 1, 2, 3 ]

array.fromRange(0, 2, 8);
// [ 0, 2, 4, 6 ]
```

[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-array/wiki/fromApply
[:running:]: https://npm.runkit.com/@extra-array/from-range
[:vhs:]: https://asciinema.org/a/331737
[:package:]: https://www.npmjs.com/package/@extra-array/from-range
[:moon:]: https://www.npmjs.com/package/@extra-array/from-range.min
[:ledger:]: https://unpkg.com/@extra-array/from-range/
