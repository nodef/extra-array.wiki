Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [max], [maxIndex].<br>
> Similar: [min], [max], [range].

```javascript
array.max(x, [fc], [fm]);
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [index, value]
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.max(x);
// [ 1, 2 ]

array.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 3, -4 ]

array.max(x, null, v => Math.abs(v));
// [ 3, -4 ]
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[:running:]: https://npm.runkit.com/@extra-array/max
[:package:]: https://www.npmjs.com/package/@extra-array/max
[:moon:]: https://www.npmjs.com/package/@extra-array/max.min
[:ledger:]: https://unpkg.com/@extra-array/max/
[max]: https://github.com/nodef/extra-array/wiki/max
[maxIndex]: https://github.com/nodef/extra-array/wiki/maxIndex
[min]: https://github.com/nodef/extra-array/wiki/min
[range]: https://github.com/nodef/extra-array/wiki/range
[:vhs:]: https://asciinema.org/a/332095
