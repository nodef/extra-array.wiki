Find indices of minimum values.

> Similar: [searchMaximumValues], [searchMinimumValues].

<br>

```javascript
function searchMinimumValues(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.searchMinimumValues(x, 2);
// → [ 2, 1 ]

xarray.searchMinimumValues(x, 3);
// → [ 2, 1, 3 ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[searchMinimumValues]: https://github.com/nodef/extra-array/wiki/searchMinimumValues
[searchMaximumValues]: https://github.com/nodef/extra-array/wiki/searchMaximumValues
