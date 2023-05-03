Find smallest values.

> Alternatives: [minimums], [minimumEntries].<br>
> Similar: [maximums], [minimums].

<br>

```javascript
function minimums(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.minimums(x, 2);
// → [ 1, 2 ]

xarray.minimums(x, 3);
// → [ 1, 2, 3 ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[minimums]: https://github.com/nodef/extra-array/wiki/minimums
[minimumEntries]: https://github.com/nodef/extra-array/wiki/minimumEntries
[maximums]: https://github.com/nodef/extra-array/wiki/maximums
