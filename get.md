Gets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
array.get(x, i);
// x: an array
// i: index (-ve: from right)
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.get(x, 1);
// 4

array.get(x, 3);
// 8
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-array/get
[:package:]: https://www.npmjs.com/package/@extra-array/get
[:moon:]: https://www.npmjs.com/package/@extra-array/get.min
[:ledger:]: https://unpkg.com/@extra-array/get/
[get]: https://github.com/nodef/extra-array/wiki/get
[getAll]: https://github.com/nodef/extra-array/wiki/getAll
[set]: https://github.com/nodef/extra-array/wiki/set
[:vhs:]: https://asciinema.org/a/332058
[remove]: https://github.com/nodef/extra-array/wiki/remove
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
