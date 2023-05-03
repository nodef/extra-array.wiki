Find first smallest value.

> Alternatives: [minimum], [minimumEntry].<br>
> Similar: [minimum], [maximum], [range].

<br>

```javascript
function minimum(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3, -4];
xarray.min(x);
// → -4

xarray.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

xarray.min(x, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [Math.min() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min() : Sugar.js](https://sugarjs.com/docs/#/Array/min)


[minimum]: https://github.com/nodef/extra-array/wiki/minimum
[maximum]: https://github.com/nodef/extra-array/wiki/maximum
[range]: https://github.com/nodef/extra-array/wiki/range
[minimumEntry]: https://github.com/nodef/extra-array/wiki/minimumEntry
