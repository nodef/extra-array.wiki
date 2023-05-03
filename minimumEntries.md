Find smallest entries.

> Alternatives: [minimums], [minimumEntries].<br>
> Similar: [maximums], [minimums].

<br>

```javascript
function minimumEntries(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.minimumEntries(x, 2);
// → [ [ 2, 1 ], [ 1, 2 ] ]

xarray.minimumEntries(x, 3);
// → [ [ 2, 1 ], [ 1, 2 ], [ 3, 3 ] ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[minimumEntries]: https://github.com/nodef/extra-array/wiki/minimumEntries
[minimums]: https://github.com/nodef/extra-array/wiki/minimums
[maximums]: https://github.com/nodef/extra-array/wiki/maximums
