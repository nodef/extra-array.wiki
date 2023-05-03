Find smallest and largest entries.

> Alternatives: [range], [rangeEntries].<br>
> Similar: [minimum], [maximum], [range].

<br>

```javascript
function rangeEntries(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3, -4];
xarray.rangeEntries(x);
// → [ [ 3, -4 ], [ 1, 2 ] ]

xarray.rangeEntries(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ [ 0, 1 ], [ 3, -4 ] ]

xarray.rangeEntries(x, null, v => Math.abs(v));
// → [ [ 0, 1 ], [ 3, -4 ] ]
```

<br>
<br>


## References

- [range() : MATLAB](https://www.mathworks.com/help/stats/range.html)


[minimum]: https://github.com/nodef/extra-array/wiki/minimum
[maximum]: https://github.com/nodef/extra-array/wiki/maximum
[range]: https://github.com/nodef/extra-array/wiki/range
[rangeEntries]: https://github.com/nodef/extra-array/wiki/rangeEntries
