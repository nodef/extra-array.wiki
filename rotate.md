Rotates values in array.

```javascript
array.rotate(x, n);
// x: an array
// n: rotate amount (-ve: left, +ve: right)
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.rotate(a, 1);
// [4, 1, 2, 3]

array.rotate(a, 2);
// [3, 4, 1, 2]

array.rotate(a, -1);
// [2, 3, 4, 1]
```

### references

- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)
- [Collections.rotate(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))
