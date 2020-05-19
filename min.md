Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
array.min(x, [fc], [fm]);
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.min(x);
// -4

array.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// 1

array.min(x, null, v => Math.abs(v));
// 1
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-array/wiki/min
[map]: https://github.com/nodef/extra-array/wiki/minOn
[:running:]: https://npm.runkit.com/@extra-array/min
[:package:]: https://www.npmjs.com/package/@extra-array/min
[:moon:]: https://www.npmjs.com/package/@extra-array/min.min
[:vhs:]: https://asciinema.org/a/319397
[:ledger:]: https://unpkg.com/@extra-array/min/
