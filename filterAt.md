Keeps values at given indices only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [filter], [filter$], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
array.filterAt(x, is);
// x:  an array (updated)
// is: indices (sorted)
// --> x
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.filterAt(x, [1, 2]);
// [ 4, 6 ]

array.filterAt(x, [1, 3]);
// [ 4, 8 ]
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[:vhs:]: https://asciinema.org/a/339744
[:running:]: https://npm.runkit.com/@extra-array/filter-at
[:package:]: https://www.npmjs.com/package/@extra-array/filter-at
[:moon:]: https://www.npmjs.com/package/@extra-array/filter-at.min
[:ledger:]: https://unpkg.com/@extra-array/filter-at/
[filter]: https://github.com/nodef/extra-array/wiki/filter
[filter$]: https://github.com/nodef/extra-array/wiki/filter$
[filterAt]: https://github.com/nodef/extra-array/wiki/filterAt
[map]: https://github.com/nodef/extra-array/wiki/map
[reject]: https://github.com/nodef/extra-array/wiki/reject
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[accumulate]: https://github.com/nodef/extra-array/wiki/accumulate
