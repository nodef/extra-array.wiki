Arrange values in order.

> Alternatives: [sort], [sort$].<br>
> Similar: [sort], [rangedSort], [partialSort], [rangedPartialSort].

<br>

```javascript
function sort(x, fc, fm, fs)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
// fs: swap function (x, i, j)
```

```javascript
const xarray = require('extra-array');


// Sort using default comparison.
var x = [-2, -3, 1, 4];
xarray.sort(x);
// → [ -3, -2, 1, 4 ]  (compares numbers)


// Sort using absolute comparison.
xarray.sort(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -2, -3, 4 ]


// Sort using absolute values.
xarray.sort(x, null, v => Math.abs(v));
// → [ 1, -2, -3, 4 ]
```

<br>
<br>


## References

- [Data.Sort.sortBy() : Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortBy)
- [Array.prototype.sort() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [std::list::sort() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/sort)
- [Array.sortBy() : Sugar.js](https://sugarjs.com/docs/#/Array/sortBy)
- [immutable-array-prototype : @azu](https://github.com/azu/immutable-array-prototype)


[sort]: https://github.com/nodef/extra-array/wiki/sort
[sort$]: https://github.com/nodef/extra-array/wiki/sort$
[partialSort]: https://github.com/nodef/extra-array/wiki/partialSort
[rangedSort]: https://github.com/nodef/extra-array/wiki/rangedSort
[rangedPartialSort]: https://github.com/nodef/extra-array/wiki/rangedPartialSort
