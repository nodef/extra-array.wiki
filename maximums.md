Find largest values.

> Alternatives: [maximums], [maximumEntries].<br>
> Similar: [maximums], [minimums].

<br>

```javascript
function maximums(x, n, fc, fm)
// x:  an array
// n:  number of values
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [4, 2, 1, 3, 5];
xarray.maximums(x, 2);
// → [ 5, 4 ]

xarray.maximums(x, 3);
// → [ 5, 4, 3 ]
```

<br>
<br>


## References

- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)


[maximums]: https://github.com/nodef/extra-array/wiki/maximums
[maximumEntries]: https://github.com/nodef/extra-array/wiki/maximumEntries
[minimums]: https://github.com/nodef/extra-array/wiki/minimums
