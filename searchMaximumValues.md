Find indices of maximum values.

> Similar: [searchMaximumValues], [searchMinimumValues].

<br>

```javascript
function searchMaximumValues(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.searchMaximumValues(x, 2);
// → [ 4, 0 ]

xarray.searchMaximumValues(x, 3);
// → [ 4, 0, 3 ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[searchMaximumValues]: https://github.com/nodef/extra-array/wiki/searchMaximumValues
[searchMinimumValues]: https://github.com/nodef/extra-array/wiki/searchMinimumValues
