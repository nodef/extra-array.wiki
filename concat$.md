Append values from arrays!

> Alternatives: [concat], [concat$].<br>
> Similar: [concat], [join].

<br>

```javascript
function concat$(x, ...ys)
// x:  an array (updated!)
// ys: arrays to append
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
var y = [3, 4];
xarray.concat$(x, y);
// → [ 1, 2, 3, 4 ]

x;
// → [ 1, 2, 3, 4 ]

var x = [1, 2];
xarray.concat$(x, y, y);
// → [ 1, 2, 3, 4, 3, 4 ]
```

<br>
<br>


## References

- [Array.concat() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [_.concat() : Lodash](https://lodash.com/docs/4.17.15#concat)
- [Array.append() : Sugar.js](https://sugarjs.com/docs/#/Array/append)


[concat]: https://github.com/nodef/extra-array/wiki/concat
[concat$]: https://github.com/nodef/extra-array/wiki/concat$
[join]: https://github.com/nodef/extra-array/wiki/join
