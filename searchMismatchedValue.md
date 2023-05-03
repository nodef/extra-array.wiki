Find first index where two arrays differ.

<br>

```javascript
function searchMismatchedValue(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
var y = [1, 2, 3, 3, 4, 5];
xarray.searchMismatchedValue(x, y);
// → 3

var x = [1, 2, 3, 4, 5];
var y = [1, 2, 3, 4, 5];
xarray.searchMismatchedValue(x, y);
// → -1
```

<br>
<br>


## References

- [std::mismatch() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/mismatch)


[searchMismatchedValue]: https://github.com/nodef/extra-array/wiki/searchMismatchedValue
