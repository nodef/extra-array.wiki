Get zero-based index for an element in array.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function index(x, i)
// x: an array
// i: ±index
```

```javascript
const xarray = require('extra-array');

var x = [2, 4, 6, 8];
xarray.index(x, 1);
// → 1

xarray.index(x, -1);
// → 3

xarray.index(x, -10);
// → 0
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[size]: https://github.com/nodef/extra-array/wiki/size
[isEmpty]: https://github.com/nodef/extra-array/wiki/isEmpty
