Generates array from function application. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$], [fromRange], [fromApply].

<br>

```javascript
array.fromApply(fn, v, [n]);
// fn: map function (v, i, x)
// v:  start value
// n:  number of values (0)
```

```javascript
const array = require("extra-array");

array.fromApply(v => v+2, 2, 4);
// [ 2, 4, 6, 8 ]

array.fromApply(v => v*2, 2, 4);
// [ 2, 4, 8, 16 ]
```

<br>
<br>


## References

- [Data.List.iterate: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:iterate)

[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-array/wiki/fromApply
[:running:]: https://npm.runkit.com/@extra-array/from-apply
[:package:]: https://www.npmjs.com/package/@extra-array/from-apply
[:moon:]: https://www.npmjs.com/package/@extra-array/from-apply.min
[:ledger:]: https://unpkg.com/@extra-array/from-apply/
[:vhs:]: https://asciinema.org/a/332055
[from$]: https://github.com/nodef/extra-array/wiki/from$
