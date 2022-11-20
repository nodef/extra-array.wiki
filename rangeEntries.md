Find smallest and largest entries.

> Alternatives: [range], [rangeEntries].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function rangeEntries(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.rangeEntries(x);
// → [ [ 3, -4 ], [ 1, 2 ] ]

array.rangeEntries(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ [ 0, 1 ], [ 3, -4 ] ]

array.rangeEntries(x, null, v => Math.abs(v));
// → [ [ 0, 1 ], [ 3, -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-array/wiki/min
[max]: https://github.com/nodef/extra-array/wiki/max
[range]: https://github.com/nodef/extra-array/wiki/range
[rangeEntries]: https://github.com/nodef/extra-array/wiki/rangeEntries
