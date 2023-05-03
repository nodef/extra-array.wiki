Find first index of minimum value.

> Similar: [searchMinimumValue], [searchMaximumValue].

<br>

```javascript
function searchMinimumValue(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3, -4];
xarray.searchMinimumValue(x);
// → 3

xarray.searchMinimumValue(x, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

xarray.searchMinimumValue(x, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [std::min_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/min_element)


[searchMinimumValue]: https://github.com/nodef/extra-array/wiki/searchMinimumValue
[searchMaximumValue]: https://github.com/nodef/extra-array/wiki/searchMaximumValue
