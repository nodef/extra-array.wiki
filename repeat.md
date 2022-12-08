Repeat an array given times.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function repeat(x, n)
// x: an array
// n: times [1]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
xarray.repeat(x, 2);
// → [ 1, 2, 1, 2 ]

xarray.repeat(x, 3);
// → [ 1, 2, 1, 2, 1, 2 ]
```

<br>
<br>


## References

- [String.prototype.repeat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
- [Collections.nCopies: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#nCopies(int,%20T))


[repeat]: https://github.com/nodef/extra-array/wiki/repeat
[cycle]: https://github.com/nodef/extra-array/wiki/cycle
[rotate]: https://github.com/nodef/extra-array/wiki/rotate
[reverse]: https://github.com/nodef/extra-array/wiki/reverse
