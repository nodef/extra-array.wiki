Picks an arbitrary prefix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [prefix], [prefixes], [isPrefix].

```javascript
array.prefix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.prefix(x);
// [ 1, 2 ]

array.prefix(x, 1);
// [ 1 ]

array.prefix(x, -1, 0.5);
// [ 1, 2 ]
```

[:running:]: https://npm.runkit.com/@extra-array/prefix
[:package:]: https://www.npmjs.com/package/@extra-array/prefix
[:moon:]: https://www.npmjs.com/package/@extra-array/prefix.min
[:vhs:]: https://asciinema.org/a/319406
[prefix]: https://github.com/nodef/extra-array/wiki/prefix
[prefixes]: https://github.com/nodef/extra-array/wiki/prefixes
[isPrefix]: https://github.com/nodef/extra-array/wiki/isPrefix
[:ledger:]: https://unpkg.com/@extra-array/prefix/
