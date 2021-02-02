Merges values from arrays.
[:package:](https://www.npmjs.com/package/@extra-array/interleave)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/interleave)
[:vhs:](https://asciinema.org/a/332069)
[:moon:](https://www.npmjs.com/package/@extra-array/interleave.min)
[:scroll:](https://unpkg.com/@extra-array/interleave/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
array.interleave(xs);
// xs: arrays
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4];
var y = [10, 20, 30, 40];
array.interleave([x, y]);
// [ 1, 10, 2, 20, 3, 30, 4, 40 ]

var y = [10, 20];
array.interleave([x, y]);
// [ 1, 10, 2, 20, 3, 4 ]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)
- [itertools.interleave: Rust](https://docs.rs/itertools/0.6.0/itertools/structs/struct.Interleave.html)

[interleave]: https://github.com/nodef/extra-array/wiki/interleave
[intermix]: https://github.com/nodef/extra-array/wiki/intermix
[interpolate]: https://github.com/nodef/extra-array/wiki/interpolate
[intersperse]: https://github.com/nodef/extra-array/wiki/intersperse
