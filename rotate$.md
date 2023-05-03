Rotate values in array!

> Alternatives: [rotate], [rotate$].<br>
> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function rotate$(x, n)
// x: an array (updated!)
// n: rotate amount (+ve: left, -ve: right) [0]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.rotate$(x, 1);
// → [ 2, 3, 4, 1 ]

x;
// → [ 2, 3, 4, 1 ]

var x = [1, 2, 3, 4];
xarray.rotate$(x, 2);
// → [ 3, 4, 1, 2 ]

var x = [1, 2, 3, 4];
xarray.rotate$(x, -1);
// → [ 4, 1, 2, 3 ]
```

<br>
<br>


## References

- [Collections.rotate() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))
- [arr-rotate : @kevva](https://www.npmjs.com/package/arr-rotate)


[rotate]: https://github.com/nodef/extra-array/wiki/rotate
[rotate$]: https://github.com/nodef/extra-array/wiki/rotate$
[repeat]: https://github.com/nodef/extra-array/wiki/repeat
[cycle]: https://github.com/nodef/extra-array/wiki/cycle
[reverse]: https://github.com/nodef/extra-array/wiki/reverse
