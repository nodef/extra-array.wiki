Find largest entry.

> Alternatives: [max], [maxEntry].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3, -4];
xarray.maxEntry(x);
// → [ 1, 2 ]

xarray.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 3, -4 ]

xarray.maxEntry(x, null, v => Math.abs(v));
// → [ 3, -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[max]: https://github.com/nodef/extra-array/wiki/max
[min]: https://github.com/nodef/extra-array/wiki/min
[range]: https://github.com/nodef/extra-array/wiki/range
[maxEntry]: https://github.com/nodef/extra-array/wiki/maxEntry
