Discards values at given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [reject], [reject$], [rejectAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
array.rejectAt(x, is);
// x:  an array
// is: indices
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.rejectAt(x, [1, 2]);
// [ 2, 8 ]

array.rejectAt(x, [1, 3]);
// [ 2, 6 ]
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[:vhs:]: https://asciinema.org/a/339803
[:running:]: https://npm.runkit.com/@extra-array/reject-at
[:package:]: https://www.npmjs.com/package/@extra-array/reject-at
[:moon:]: https://www.npmjs.com/package/@extra-array/reject-at.min
[:ledger:]: https://unpkg.com/@extra-array/reject-at/
[reject]: https://github.com/nodef/extra-array/wiki/reject
[reject$]: https://github.com/nodef/extra-array/wiki/reject$
[rejectAt]: https://github.com/nodef/extra-array/wiki/rejectAt
[map]: https://github.com/nodef/extra-array/wiki/map
[filter]: https://github.com/nodef/extra-array/wiki/filter
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[accumulate]: https://github.com/nodef/extra-array/wiki/accumulate
