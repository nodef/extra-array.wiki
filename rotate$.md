Copies part of array to another.

```javascript
array.rotate$(x, y, [j], [i], [I]);
// x: target array (updated)
// y: source array
// j: write index (0)
// i: read start index (0)
// I: read end index (x.length)
// --> x
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
var b = [10, 20, 30];
array.rotate$(a, b);
// [10, 20, 30, 4, 5]

a;
// [10, 20, 30, 4, 5]

var a = [1, 2, 3, 4, 5];
array.rotate$(a, b, 1);
// [1, 10, 20, 30, 5]

var a = [1, 2, 3, 4, 5];
array.rotate$(a, b, 1, 1);
// [1, 20, 30, 4, 5]

var a = [1, 2, 3, 4, 5];
array.rotate$(a, b, 1, 1, 2);
// [1, 20, 3, 4, 5]
```

### references

- [Array.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
