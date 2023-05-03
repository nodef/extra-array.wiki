Examine if two arrays are equal.

> Similar: [compare], [isEqual].

<br>

```javascript
function isEqual(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
xarray.isEqual(x, [1, 2]);
// → true

xarray.isEqual(x, [11, 12]);
// → false

xarray.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// → true

xarray.isEqual(x, [11, 12], null, v => v % 10);
// → true
```

<br>
<br>


## References

- [Array.isEqual() : Sugar.js](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal : @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal : @moroshko](https://www.npmjs.com/package/shallow-equal)


[compare]: https://github.com/nodef/extra-array/wiki/compare
[isEqual]: https://github.com/nodef/extra-array/wiki/isEqual
