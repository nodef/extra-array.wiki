Rotates values in array. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [rotate], [rotate$].<br>
> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
array.rotate$(x, [n]);
// x: an array (updated)
// n: rotate amount (+ve: left, -ve: right)
// --> x
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4];
array.rotate$(x, 1);
// [ 2, 3, 4, 1 ]

x;
// [ 2, 3, 4, 1 ]

var x = [1, 2, 3, 4];
array.rotate$(x, 2);
// [ 3, 4, 1, 2 ]

var x = [1, 2, 3, 4];
array.rotate$(x, -1);
// [ 4, 1, 2, 3 ]
```

<br>
<br>


## References

- [Collections.rotate: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))
- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)

[:running:]: https://npm.runkit.com/@extra-array/rotate-update
[:package:]: https://www.npmjs.com/package/@extra-array/rotate-update
[:moon:]: https://www.npmjs.com/package/@extra-array/rotate-update.min
[:ledger:]: https://unpkg.com/@extra-array/rotate-update/
[rotate]: https://github.com/nodef/extra-array/wiki/rotate
[rotate$]: https://github.com/nodef/extra-array/wiki/rotate$
[:vhs:]: https://asciinema.org/a/332120
[repeat]: https://github.com/nodef/extra-array/wiki/repeat
[cycle]: https://github.com/nodef/extra-array/wiki/cycle
[reverse]: https://github.com/nodef/extra-array/wiki/reverse
