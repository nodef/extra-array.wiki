Copies part of array within. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [copyWithin], [copyWithin$].<br>
> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
array.copyWithin$(x, [j], [i], [I]);
// x: an array (updated)
// j: write index (0)
// i: read start index (0)
// I: read end index (X)
// --> x
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3);
// [ 1, 2, 3, 1, 2 ]

x;
// [ 1, 2, 3, 1, 2 ]

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3, 1);
// [ 1, 2, 3, 2, 3 ]

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3, 1, 2);
// [ 1, 2, 3, 2, 5 ]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)

[:running:]: https://npm.runkit.com/@extra-array/copy-within-update
[:package:]: https://www.npmjs.com/package/@extra-array/copy-within-update
[:moon:]: https://www.npmjs.com/package/@extra-array/copy-within-update.min
[:ledger:]: https://unpkg.com/@extra-array/copy-within-update/
[copyWithin]: https://github.com/nodef/extra-array/wiki/copyWithin
[copyWithin$]: https://github.com/nodef/extra-array/wiki/copyWithin$
[copy]: https://github.com/nodef/extra-array/wiki/copy
[:vhs:]: https://asciinema.org/a/332031
[moveWithin]: https://github.com/nodef/extra-array/wiki/moveWithin
