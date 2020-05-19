Finds smallest and largest values. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.range(x, [fn]);
// x:  an array
// fn: compare function (a, b)
// --> [min, max]
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.range(x);
// [ -4, 2 ]

array.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -4 ]

array.range(x, null, v => Math.abs(v));
// [ 1, -4 ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[compare]: https://github.com/nodef/extra-array/wiki/range
[map]: https://github.com/nodef/extra-array/wiki/rangeOn
[:running:]: https://npm.runkit.com/@extra-array/range
[:package:]: https://www.npmjs.com/package/@extra-array/range
[:moon:]: https://www.npmjs.com/package/@extra-array/range.min
[:vhs:]: https://asciinema.org/a/319410
