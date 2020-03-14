Copies part of array within.

```javascript
array.copyWithin(x, j, [i], [I]);
// x: an array
// j: write index
// i: read start index (0)
// I: read end index   (x.length)
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
array.copyWithin(a, 3);
// [1, 2, 3, 1, 2]

array.compare(a, 3, 1);
// [1, 2, 3, 2, 3]

array.compare(a, 3, 1, 2);
// [1, 2, 3, 2, 5]
```

### references

- [String.prototype.localeCompare(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)
