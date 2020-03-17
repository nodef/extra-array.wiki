Breaks array after given indices.

```javascript
array.cutRight(x, is);
// x:  an array
// is: split indices (sorted)
// --> [...pieces]
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
array.slice$(a, 2);
// [3, 4, 5]

a;
// [3, 4, 5]

var b = [1, 2, 3, 4, 5];
array.slice$(b, 2, 4);
// [3, 4]

b;
// [3, 4]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
