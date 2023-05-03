Compare two arrays (lexicographically).

> Similar: [compare], [isEqual].

<br>

```javascript
function compare(x, y, fc, fm)
// x:  an array
// y:  another array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
var y = [1, 2, 3];
xarray.compare(x, y);
// → -1

var y = [1, 2];
xarray.compare(x, y);
// → 0

var y = [1, -2];
xarray.compare(x, y);
// → 1

xarray.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

xarray.compare(x, y, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [String.localeCompare() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [std::basic_string::compare : cppreference.com](https://en.cppreference.com/w/cpp/string/basic_string/compare)
- [String.Compare() : .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)


[compare]: https://github.com/nodef/extra-array/wiki/compare
[isEqual]: https://github.com/nodef/extra-array/wiki/isEqual
