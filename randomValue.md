Pick an arbitrary value.

> Similar: [randomValue], [values], [hasValue], [searchValue].

<br>

```javascript
function randomValue(x, fr)
// x:  an array
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.randomValue(x);
// → 3

xarray.randomValue(x);
// → 2
```

<br>
<br>


## References

- [Array.sample() : Sugar.js](https://sugarjs.com/docs/#/Array/sample)


[randomValue]: https://github.com/nodef/extra-array/wiki/randomValue
[values]: https://github.com/nodef/extra-array/wiki/values
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[searchValue]: https://github.com/nodef/extra-array/wiki/searchValue
