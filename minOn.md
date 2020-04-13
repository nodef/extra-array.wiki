Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.minOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.minOn(x);
// -4

array.minOn(x, v => Math.abs(v));
// 1
```

### references

- [Math.min(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-array/wiki/min
[map]: https://github.com/nodef/extra-array/wiki/minOn
[:running:]: https://npm.runkit.com/@extra-array/min-on
[:package:]: https://www.npmjs.com/package/@extra-array/min-on
[:moon:]: https://www.npmjs.com/package/@extra-array/min-on.min
[:vhs:]: https://asciinema.org/a/319398
