Flatten nested array to given depth.

> Alternatives: [flat], [flatMap].

<br>

```javascript
function flat(x, n, fm, ft)
// x:  a nested array
// n:  maximum depth [-1 ⇒ all]
// fm: map function (v, i, x)
// ft: flatten test function (v, i, x) [is]
```

```javascript
const xarray = require('extra-array');

var x = [[1, 2], [3, [4, [5]]]];
xarray.flat(x);
// → [ 1, 2, 3, 4, 5 ]

xarray.flat(x, 1);
// → [ 1, 2, 3, [ 4, [ 5 ] ] ]

xarray.flat(x, 2);
// → [ 1, 2, 3, 4, [ 5 ] ]
```

<br>
<br>


## References

- [Array.flat() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten() : Lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep() : Lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth() : Lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten() : Sugar.js](https://sugarjs.com/docs/#/Array/flatten)


[flat]: https://github.com/nodef/extra-array/wiki/flat
[flatMap]: https://github.com/nodef/extra-array/wiki/flatMap
