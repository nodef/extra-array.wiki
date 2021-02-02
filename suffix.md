Picks an arbitrary suffix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [suffix], [suffixes], [hasSuffix].

<br>

```javascript
array.suffix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3];
array.suffix(x);
// [ 2, 3 ]

array.suffix(x, 1);
// [ 3 ]

array.suffix(x, -1, 0.5);
// [ 2, 3 ]
```

[:running:]: https://npm.runkit.com/@extra-array/suffix
[:package:]: https://www.npmjs.com/package/@extra-array/suffix
[:moon:]: https://www.npmjs.com/package/@extra-array/suffix.min
[suffix]: https://github.com/nodef/extra-array/wiki/suffix
[suffixes]: https://github.com/nodef/extra-array/wiki/suffixes
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[:ledger:]: https://unpkg.com/@extra-array/suffix/
[:vhs:]: https://asciinema.org/a/332140
