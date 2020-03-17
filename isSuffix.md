Checks if array ends with a suffix.

```javascript
array.isSuffix(x, y, [fn]);
// x:  an array
// y:  suffix?
// fn: compare function (a, b)
// --> true if suffix
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.isSuffix(a, [2, 3, 4]);
// true

array.isSuffix(a, [3, 4]);
// true

array.isSuffix(a, [4, 3]);
// false
```

### references

- [Data.List.isSuffixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [String.prototype.endsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)
