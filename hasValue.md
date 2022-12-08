Examine if array has a value.

> Similar: [randomValue], [values], [hasValue], [searchValue].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  an array
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3];
xarray.hasValue(x, 3);
// → false

xarray.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

xarray.hasValue(x, 3, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[randomValue]: https://github.com/nodef/extra-array/wiki/randomValue
[values]: https://github.com/nodef/extra-array/wiki/values
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[searchValue]: https://github.com/nodef/extra-array/wiki/searchValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
