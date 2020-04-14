Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [value], [values], [isValue].

```javascript
array.value(x, [r]);
// x: an array
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.value(x);
// 3

array.value(x, 0.5);
// 2
```

[:running:]: https://npm.runkit.com/@extra-array/suffix
[:package:]: https://www.npmjs.com/package/@extra-array/suffix
[:moon:]: https://www.npmjs.com/package/@extra-array/suffix.min
[:running:]: https://npm.runkit.com/@extra-array/value
[:vhs:]: https://asciinema.org/a/320032
[:package:]: https://www.npmjs.com/package/@extra-array/value
[:moon:]: https://www.npmjs.com/package/@extra-array/value.min
[value]: https://github.com/nodef/extra-array/wiki/value
[values]: https://github.com/nodef/extra-array/wiki/values
[isValue]: https://github.com/nodef/extra-array/wiki/isValue
