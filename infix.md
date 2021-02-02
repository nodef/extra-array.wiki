Picks an arbitrary infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [infix], [infixes], [hasInfix], [searchInfix].

<br>

```javascript
array.infix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.infix(x);
// [ 1, 2 ]

array.infix(x, 1);
// [ 2 ]

array.infix(x, 1, 0.5);
// [ 2 ]
```

[:running:]: https://npm.runkit.com/@extra-array/infix
[:package:]: https://www.npmjs.com/package/@extra-array/infix
[:moon:]: https://www.npmjs.com/package/@extra-array/infix.min
[infix]: https://github.com/nodef/extra-array/wiki/infix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[:ledger:]: https://unpkg.com/@extra-array/infix/
[:vhs:]: https://asciinema.org/a/332066
[searchInfix]: https://github.com/nodef/extra-array/wiki/searchInfix
