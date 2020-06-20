Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [min], [minIndex].<br>
> Similar: [min], [max], [range].

```javascript
array.min(x, [fc], [fm]);
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [index, value]
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.min(x);
// [ 3, -4 ]

array.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 0, 1 ]

array.min(x, null, v => Math.abs(v));
// [ 0, 1 ]
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[:running:]: https://npm.runkit.com/@extra-array/min
[:package:]: https://www.npmjs.com/package/@extra-array/min
[:moon:]: https://www.npmjs.com/package/@extra-array/min.min
[:ledger:]: https://unpkg.com/@extra-array/min/
[min]: https://github.com/nodef/extra-array/wiki/min
[minIndex]: https://github.com/nodef/extra-array/wiki/minIndex
[max]: https://github.com/nodef/extra-array/wiki/max
[range]: https://github.com/nodef/extra-array/wiki/range
[:vhs:]: https://asciinema.org/a/332100
