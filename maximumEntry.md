Find first largest entry.

> Alternatives: [maximum], [maximumEntry].<br>
> Similar: [minimum], [maximum], [range].

<br>

```javascript
function maximumEntry(x, fc, fm)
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

- [Math.max() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max() : Sugar.js](https://sugarjs.com/docs/#/Array/max)


[maximum]: https://github.com/nodef/extra-array/wiki/maximum
[minimum]: https://github.com/nodef/extra-array/wiki/minimum
[range]: https://github.com/nodef/extra-array/wiki/range
[maximumEntry]: https://github.com/nodef/extra-array/wiki/maximumEntry
