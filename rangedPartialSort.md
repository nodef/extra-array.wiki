Partially arrange a range of values in order.

> Alternatives: [rangedPartialSort], [rangedPartialSort$].<br>
> Similar: [sort], [rangedSort], [partialSort], [rangedPartialSort].

<br>

```javascript
function rangedPartialSort(x, i, I, n, fc, fm, fs)
// x:  an array
// i:  begin index
// I:  end index (exclusive)
// n:  minimum number of values to sort
// fc: compare function (a, b)
// fm: map function (v, i, x)
// fs: swap function (x, i, j)
```

```javascript
const xarray = require('extra-array');


// Sort a range of values (index 0 to 3).
var x = [4, -3, 1, -2];
xarray.rangedPartialSort(x, 0, 3, 3);
// → [ -3, 1, 4, -2 ] (compares numbers)


// Partially sort a range of values (index 0 to 3).
// First 2 values are guaranteed to be sorted.
xarray.rangedPartialSort(x, 0, 3, 2);
// → [ -3, 1, 4, -2 ]


// Partially sort using absolute values.
xarray.rangedPartialSort(x, 0, 3, 2, null, v => Math.abs(v));
// → [ 1, -3, 4, -2 ]
```

<br>
<br>


## References

- [std::partial_sort() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/partial_sort)
- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)
- [Array.prototype.sort() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)


[sort]: https://github.com/nodef/extra-array/wiki/sort
[partialSort]: https://github.com/nodef/extra-array/wiki/partialSort
[partialSort$]: https://github.com/nodef/extra-array/wiki/partialSort$
[rangedSort]: https://github.com/nodef/extra-array/wiki/rangedSort
[rangedPartialSort]: https://github.com/nodef/extra-array/wiki/rangedPartialSort
[rangedPartialSort$]: https://github.com/nodef/extra-array/wiki/rangedPartialSort$
