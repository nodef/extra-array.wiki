Flatten nested array, based on map function.

> Alternatives: [flat], [flatMap].

<br>

```javascript
function flatMap(x, fm, ft)
// x:  an array
// fm: map function (v, i, x)
// ft: flatten test function (v, i, x) [is]
```

```javascript
const xarray = require('extra-array');

var x = [[1, 2], [3, [4, [5]]]];
xarray.flatMap(x);
// → [ 1, 2, 3, [ 4, [ 5 ] ] ]

xarray.flatMap(x, v => xarray.flat(v, 1));
// → [ 1, 2, 3, 4, [ 5 ] ]

xarray.flatMap(x, v => xarray.flat(v));
// → [ 1, 2, 3, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.flatMap: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)


[flat]: https://github.com/nodef/extra-array/wiki/flat
[flatMap]: https://github.com/nodef/extra-array/wiki/flatMap
