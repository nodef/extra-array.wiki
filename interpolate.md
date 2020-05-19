Estimates new values between existing ones. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [interleave], [intermix], [intersperse], [interpolate].

```javascript
array.interpolate(x, fn);
// x:  an array
// fn: combine function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.interpolate(x, (a, b) => (a + b)/2);
// [ 1, 1.5, 2, 2.5, 3 ]
```

[interleave]: https://github.com/nodef/extra-array/wiki/interleave
[intermix]: https://github.com/nodef/extra-array/wiki/intermix
[intersperse]: https://github.com/nodef/extra-array/wiki/intersperse
[interpolate]: https://github.com/nodef/extra-array/wiki/interpolate
[:running:]: https://npm.runkit.com/@extra-array/interpolate
[:vhs:]: https://asciinema.org/a/331742
[:package:]: https://www.npmjs.com/package/@extra-array/interpolate
[:moon:]: https://www.npmjs.com/package/@extra-array/interpolate.min
[:ledger:]: https://unpkg.com/@extra-array/interpolate/
