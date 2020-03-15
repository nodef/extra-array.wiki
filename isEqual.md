Compares two arrays.

```javascript
array.compare(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const array = require('extra-array');

array.compare([1], [1, 2]);
// -1

array.compare([1, 2], [1, 2]);
// 0

array.compare([1, 2], [1, 1]);
// 1
```

### references

- [String.prototype.localeCompare(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)
