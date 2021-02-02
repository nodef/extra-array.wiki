Gets values at indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
array.getAll(x, is);
// x:  an array
// is: indices
```

```javascript
const array = require("extra-array");

var x = [2, 4, 6, 8];
array.getAll(x, [1, 2]);
// [ 4, 6 ]

array.getAll(x, [1, 3]);
// [ 4, 8 ]
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))

[:running:]: https://npm.runkit.com/@extra-array/get-all
[:package:]: https://www.npmjs.com/package/@extra-array/get-all
[:moon:]: https://www.npmjs.com/package/@extra-array/get-all.min
[:ledger:]: https://unpkg.com/@extra-array/get-all/
[get]: https://github.com/nodef/extra-array/wiki/get
[getAll]: https://github.com/nodef/extra-array/wiki/getAll
[set]: https://github.com/nodef/extra-array/wiki/set
[:vhs:]: https://asciinema.org/a/332059
[remove]: https://github.com/nodef/extra-array/wiki/remove
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
