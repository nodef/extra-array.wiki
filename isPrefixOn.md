Checks if array starts with a prefix.

```javascript
array.isPrefixOn(x, y, [fn], [ths]);
// x:   an array
// y:   prefix?
// fn   map function (v, i, x)
// ths: this argument
// --> true if prefix
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.isPrefix(a, [1, 2, 3]);
// true

array.isPrefix(a, [1, 2]);
// true

array.isPrefix(a, [2, 1]);
// false
```

### references

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [String.prototype.startsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [array-starts-with: @oprogramador](https://www.npmjs.com/package/array-starts-with)
