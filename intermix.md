Places values of an array between another.
[:package:](https://www.npmjs.com/package/@extra-array/intermix)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/intermix)
[:vhs:](https://asciinema.org/a/332070)
[:moon:](https://www.npmjs.com/package/@extra-array/intermix.min)
[:scroll:](https://unpkg.com/@extra-array/intermix/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
array.intermix(x, y, [m], [n], [s], [t]);
// x: an array
// y: another array
// m: number of values from x (1)
// n: number of values from y (1)
// s: step size for x (m)
// t: step size for y (n)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4];
var y = [10, 20, 30];
array.intermix(x, [10]);
// [ 1, 10, 2, 10, 3, 10, 4 ]

array.intermix(x, y);
// [ 1, 10, 2, 20, 3, 30, 4 ]

array.intermix(x, y, 2);
// [ 1, 2, 10, 3, 4 ]

array.intermix(x, y, 1, 2);
// [ 1, 10, 20, 2, 30, 10, 3, 20, 30, 4 ]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)

[interleave]: https://github.com/nodef/extra-array/wiki/interleave
[intermix]: https://github.com/nodef/extra-array/wiki/intermix
[interpolate]: https://github.com/nodef/extra-array/wiki/interpolate
[intersperse]: https://github.com/nodef/extra-array/wiki/intersperse
