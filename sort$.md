Arrange values in order.

> Alternatives: [sort], [sort$].<br>
> Similar: [sort], [merge].

<br>

```javascript
function sort$(x, fc, fm)
// x:  an array (updated!)
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [-2, -3, 1, 4];
xarray.sort$(x);
// → [ -3, -2, 1, 4 ] (compares numbers)

x;
// → [ -3, -2, 1, 4 ]

var x = [-2, -3, 1, 4];
xarray.sort$(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -2, -3, 4 ]

var x = [-2, -3, 1, 4];
xarray.sort$(x, null, v => Math.abs(v));
// → [ 1, -2, -3, 4 ]
```

<br>
<br>


## References

- [Data.Sort.sortBy() : Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortBy)
- [Array.prototype.sort() : MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Array.sortBy() : sugarjs](https://sugarjs.com/docs/#/Array/sortBy)
- [std::list::sort() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/sort)


[sort]: https://github.com/nodef/extra-array/wiki/sort
[sort$]: https://github.com/nodef/extra-array/wiki/sort$
[merge]: https://github.com/nodef/extra-array/wiki/merge
