Finds largest value. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.max(x, [fn]);
// x:  an array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.max(x);
// 2

array.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// -4

array.max(x, null, v => Math.abs(v));
// -4
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[compare]: https://github.com/nodef/extra-array/wiki/max
[map]: https://github.com/nodef/extra-array/wiki/maxOn
[:running:]: https://npm.runkit.com/@extra-array/max
[:package:]: https://www.npmjs.com/package/@extra-array/max
[:moon:]: https://www.npmjs.com/package/@extra-array/max.min
[:vhs:]: https://asciinema.org/a/319393
