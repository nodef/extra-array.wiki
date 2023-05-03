Examine if array has an unsorted value.

> Similar: [isSorted], [hasUnsortedValue], [searchUnsortedValue].

<br>

```javascript
function hasUnsortedValue(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.hasUnsortedValue(x, (a, b) => a-b);
// → false

var x = [1, 2, 8, 4, 5];
xarray.hasUnsortedValue(x, (a, b) => a-b);
// → true
```

<br>
<br>


## References

- [std::is_sorted() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/is_sorted)


[hasUnsortedValue]: https://github.com/nodef/extra-array/wiki/hasUnsortedValue
[isSorted]: https://github.com/nodef/extra-array/wiki/isSorted
[searchUnsortedValue]: https://github.com/nodef/extra-array/wiki/searchUnsortedValue
