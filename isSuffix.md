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

var x = [1, 2, 3, 4];
array.isSuffixOn(x, [3, 4]);
// true

array.isSuffixOn(x, [-3, -4]);
// false

array.isSuffixOn(x, [-3, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isSuffixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [String.prototype.endsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)
