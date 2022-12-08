Append values from arrays.

> Alternatives: [concat], [concat$].<br>
> Similar: [concat], [join].

<br>

```javascript
function concat(...xs)
// xs: arrays
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
var y = [3, 4];
xarray.concat(x, y);
// → [ 1, 2, 3, 4 ]

xarray.concat(x, y, y);
// → [ 1, 2, 3, 4, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)


[concat]: https://github.com/nodef/extra-array/wiki/concat
[concat$]: https://github.com/nodef/extra-array/wiki/concat$
[join]: https://github.com/nodef/extra-array/wiki/join
