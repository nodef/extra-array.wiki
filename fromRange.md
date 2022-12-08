Generate array from given number range.

> Alternatives: [from], [from$].<br>
> Similar: [from], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromRange(v, V, dv)
// v:  start number
// V:  end number, excluding
// dv: step size [1]
```

```javascript
const xarray = require('extra-array');

xarray.fromRange(0, 4);
// → [ 0, 1, 2, 3 ]

xarray.fromRange(0, 8, 2);
// → [ 0, 2, 4, 6 ]
```


[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-array/wiki/fromApplication
[from$]: https://github.com/nodef/extra-array/wiki/from$
[fromInvocation]: https://github.com/nodef/extra-array/wiki/fromInvocation
