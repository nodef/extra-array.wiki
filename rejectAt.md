Discards values at given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [map], [filter], [reject], [reduce], [accumulate].
> Alternatives: [get], [getAll].<br>
> Similar: [get], [set].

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

### references

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[:vhs:]: https://asciinema.org/a/339803
[:running:]: https://npm.runkit.com/@extra-array/reject-at
[:package:]: https://www.npmjs.com/package/@extra-array/reject-at
[:moon:]: https://www.npmjs.com/package/@extra-array/reject-at.min
[:ledger:]: https://unpkg.com/@extra-array/reject-at/
