Find largest entries.

> Alternatives: [maximums], [maximumEntries].<br>
> Similar: [maximums], [minimums].

<br>

```javascript
function maximumEntries(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.maximumEntries(x, 2);
// → [ [ 4, 5 ], [ 0, 4 ] ]

xarray.maximumEntries(x, 3);
// → [ [ 4, 5 ], [ 0, 4 ], [ 3, 3 ] ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[maximumEntries]: https://github.com/nodef/extra-array/wiki/maximumEntries
[maximums]: https://github.com/nodef/extra-array/wiki/maximums
[minimums]: https://github.com/nodef/extra-array/wiki/minimums
