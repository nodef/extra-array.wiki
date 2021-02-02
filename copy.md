Copies part of array to another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [copy], [copy$].<br>
> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
array.copy(x, y, [j], [i], [I]);
// x: target array
// y: source array
// j: write index (0)
// i: read start index (0)
// I: read end index (X)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
var y = [10, 20, 30];
array.copy(x, y);
// [ 10, 20, 30, 4, 5 ]

array.copy(x, y, 1);
// [ 1, 10, 20, 30, 5 ]

array.copy(x, y, 1, 1);
// [ 1, 20, 30, 4, 5 ]

array.copy(x, y, 1, 1, 2);
// [ 1, 20, 3, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [Collections.copy: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#copy(java.util.List,%20java.util.List))

[:running:]: https://npm.runkit.com/@extra-array/copy
[:package:]: https://www.npmjs.com/package/@extra-array/copy
[:moon:]: https://www.npmjs.com/package/@extra-array/copy.min
[:ledger:]: https://unpkg.com/@extra-array/copy/
[copy]: https://github.com/nodef/extra-array/wiki/copy
[copy$]: https://github.com/nodef/extra-array/wiki/copy$
[copyWithin]: https://github.com/nodef/extra-array/wiki/copyWithin
[:vhs:]: https://asciinema.org/a/332030
[moveWithin]: https://github.com/nodef/extra-array/wiki/moveWithin
