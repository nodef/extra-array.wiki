Repeats an array given times. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
array.repeat(x, [n]);
// x: an array
// n: times (1)
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.repeat(x, 2);
// [ 1, 2, 1, 2 ]

array.repeat(x, 3);
// [ 1, 2, 1, 2, 1, 2 ]
```

<br>
<br>


## References

- [String.prototype.repeat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
- [Collections.nCopies: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#nCopies(int,%20T))

[:running:]: https://npm.runkit.com/@extra-array/repeat
[:package:]: https://www.npmjs.com/package/@extra-array/repeat
[:moon:]: https://www.npmjs.com/package/@extra-array/repeat.min
[:ledger:]: https://unpkg.com/@extra-array/repeat/
[repeat]: https://github.com/nodef/extra-array/wiki/repeat
[cycle]: https://github.com/nodef/extra-array/wiki/cycle
[:vhs:]: https://asciinema.org/a/332116
[rotate]: https://github.com/nodef/extra-array/wiki/rotate
[reverse]: https://github.com/nodef/extra-array/wiki/reverse
