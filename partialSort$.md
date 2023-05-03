Partially arrange values in order!

> Alternatives: [partialSort], [partialSort$].<br>
> Similar: [sort], [rangedSort], [partialSort], [rangedPartialSort].

<br>

```javascript
function partialSort$(x, n, fc, fm, fs)
// x:  an array (updated!)
// n:  minimum number of values to sort
// fc: compare function (a, b)
// fm: map function (v, i, x)
// fs: swap function (x, i, j)
```

```javascript
const xarray = require('extra-array');


// Partially sort, such that first 2 values are guaranteed to be sorted.
var x = [4, -3, 1, -2];
xarray.partialSort(x, 2);
// → [ -3, 1, 4, -2 ]  (x is updated!)
x;
// → [ -3, 1, 4, -2 ]


// Partially sort using absolute values.
var x = [4, -3, 1, -2];
xarray.partialSort(x, 2, null, v => Math.abs(v));
// → [ 1, -3, 4, -2 ]
```

<br>
<br>


## References

- [std::partial_sort() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/partial_sort)
- [std::nth_element() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/nth_element)
- [Array.prototype.sort() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)


[sort]: https://github.com/nodef/extra-array/wiki/sort
[sort$]: https://github.com/nodef/extra-array/wiki/sort$
[partialSort]: https://github.com/nodef/extra-array/wiki/partialSort
[partialSort$]: https://github.com/nodef/extra-array/wiki/partialSort$
[rangedSort]: https://github.com/nodef/extra-array/wiki/rangedSort
[rangedPartialSort]: https://github.com/nodef/extra-array/wiki/rangedPartialSort
