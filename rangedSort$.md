Arrange a range of values in order!

> Alternatives: [rangedSort], [rangedSort$].<br>
> Similar: [sort], [rangedSort], [partialSort], [rangedPartialSort].

<br>

```javascript
function rangedSort$(x, i, I, fc, fm, fs)
// x:  an array (updated!)
// i:  begin index
// I:  end index (exclusive)
// fc: compare function (a, b)
// fm: map function (v, i, x)
// fs: swap function (x, i, j)
```

```javascript
const xarray = require('extra-array');


// Sort a range of values (index 0 to 2).
var x = [4, -3, 1, -2];
xarray.rangedSort$(x, 0, 2);
// → [ -3, 4, 1, -2 ]  (compares numbers, x is updated!)
x;
// → [ -3, 4, 1, -2 ]

// Sort a range of values (index 0 to 3).
var x = [4, -3, 1, -2];
xarray.rangedSort$(x, 0, 2);
// → [ -3, 1, 4, -2 ]


// Sort using absolute values.
var x = [4, -3, 1, -2];
xarray.rangedSort$(x, 0, 3, null, v => Math.abs(v));
// → [ 1, -3, 4, -2 ]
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
[rangedSort]: https://github.com/nodef/extra-array/wiki/rangedSort
[rangedSort$]: https://github.com/nodef/extra-array/wiki/rangedSort$
[partialSort]: https://github.com/nodef/extra-array/wiki/partialSort
[rangedPartialSort]: https://github.com/nodef/extra-array/wiki/rangedPartialSort
