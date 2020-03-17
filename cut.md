Breaks array at given indices.

```javascript
array.cut(x, is);
// x:  an array
// is: split indices (sorted)
// --> [...pieces]
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.cut(x, [1, 3]);
// [[1], [2, 3], [4, 5]]

array.cut(x, [0, 4]);
// [[], [1, 2, 3, 4], [5]]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
