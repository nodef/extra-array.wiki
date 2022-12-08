Get part of an array.

> Alternatives: [slice], [slice$].

<br>

```javascript
function slice$(x, i, I)
// x: an array (updated!)
// i: start index [0]
// I: end index [|x|]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.slice$(x, 2);
// → [ 3, 4, 5 ]

x;
// → [ 3, 4, 5 ]

var x = [1, 2, 3, 4, 5];
xarray.slice$(x, 2, 4);
// → [ 3, 4 ]

var x = [1, 2, 3, 4, 5];
xarray.slice$(x, -3, -1);
// → [ 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.slice: lodash](https://lodash.com/docs/4.17.15#slice)


[slice]: https://github.com/nodef/extra-array/wiki/slice
[slice$]: https://github.com/nodef/extra-array/wiki/slice$
