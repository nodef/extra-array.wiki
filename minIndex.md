Finds index of smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [min], [minIndex].<br>
> Similar: [min], [max], [range].

```javascript
array.minIndex(x, [fc], [fm]);
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.minIndex(x);
// 3                ^

array.minIndex(x, (a, b) => Math.abs(a) - Math.abs(b));
// 0     ^

array.minIndex(x, null, v => Math.abs(v));
// 0     ^
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[range]: https://github.com/nodef/extra-array/wiki/range
[:running:]: https://npm.runkit.com/@extra-array/min-index
[:vhs:]: https://asciinema.org/a/331748
[:package:]: https://www.npmjs.com/package/@extra-array/min-index
[:moon:]: https://www.npmjs.com/package/@extra-array/min-index.min
[:ledger:]: https://unpkg.com/@extra-array/min-index/
[min]: https://github.com/nodef/extra-array/wiki/min
[minIndex]: https://github.com/nodef/extra-array/wiki/minIndex
[max]: https://github.com/nodef/extra-array/wiki/max
