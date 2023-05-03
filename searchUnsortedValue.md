Find first index of an unsorted value.

> Similar: [isSorted], [hasUnsortedValue], [searchUnsortedValue].

<br>

```javascript
function searchUnsortedValue(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');


// Example for searchUnsortedValue
var x = [1, 2, 3, 4, 5];
xarray.searchUnsortedValue(x);
// → -1

var x = [1, 2, 8, 4, 5];
xarray.searchUnsortedValue(x);
// → 2
```

<br>
<br>


## References

- [std::is_sorted_until() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/is_sorted_until)


[searchUnsortedValue]: https://github.com/nodef/extra-array/wiki/searchUnsortedValue
[isSorted]: https://github.com/nodef/extra-array/wiki/isSorted
[hasUnsortedValue]: https://github.com/nodef/extra-array/wiki/hasUnsortedValue
