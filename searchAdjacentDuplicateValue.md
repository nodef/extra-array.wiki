Find first index of an adjacent duplicate value.

<br>

```javascript
function searchAdjacentDuplicateValue(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

<br>

```javascript
const xarray = require('extra-array');


// Example for searchAdjacentDuplicateValue
var x = [1, 2, 3, 4, 5];
xarray.searchAdjacentDuplicateValue(x);
// → -1

var x = [1, 2, 3, 3, 4, 5];
xarray.searchAdjacentDuplicateValue(x);
// → 2
```

<br>
<br>


## References

- [std::adjacent_find() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/adjacent_find)


[searchAdjacentDuplicateValue]: https://github.com/nodef/extra-array/wiki/searchAdjacentDuplicateValue
