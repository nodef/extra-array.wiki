Breaks array after given indices.

```javascript
array.cutRight(x, is);
// x:  an array
// is: split indices (sorted)
// --> [...pieces]
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.cutRight(x, [1, 3]);
// [[1, 2], [3, 4], [5]]

array.cutRight(x, [0, 4]);
// [[1], [2, 3, 4, 5], []]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
