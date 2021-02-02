Generates array from given number range.
[:package:](https://www.npmjs.com/package/@extra-array/from-range)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/from-range)
[:vhs:](https://asciinema.org/a/332057)
[:moon:](https://www.npmjs.com/package/@extra-array/from-range.min)
[:scroll:](https://unpkg.com/@extra-array/from-range/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Alternatives: [from], [from$], [fromRange], [fromApply].

<br>

```javascript
array.fromRange(v, [V], [s]);
// v: start number
// V: end number, excluding (v)
// s: step size (1)
```

```javascript
const array = require("extra-array");

array.fromRange(0, 4);
// [ 0, 1, 2, 3 ]

array.fromRange(0, 8, 2);
// [ 0, 2, 4, 6 ]
```

[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-array/wiki/fromApply
[from$]: https://github.com/nodef/extra-array/wiki/from$
