Examine if array is sorted.

> Similar: [isSorted], [hasUnsortedValue], [searchUnsortedValue].

<br>

```javascript
function isSorted(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.isSorted(x, (a, b) => a-b);
// → true

var x = [1, 2, 8, 4, 5];
xarray.isSorted(x, (a, b) => a-b);
// → false
```

<br>
<br>


## References

- [std::is_sorted() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/is_sorted)


[isSorted]: https://github.com/nodef/extra-array/wiki/isSorted
[hasUnsortedValue]: https://github.com/nodef/extra-array/wiki/hasUnsortedValue
[searchUnsortedValue]: https://github.com/nodef/extra-array/wiki/searchUnsortedValue
