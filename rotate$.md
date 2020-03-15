Rotates values in array.

```javascript
array.rotate$(x, n);
// x: an array (updated)
// n: rotate amount (-ve: left, +ve: right)
// --> x
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.rotate$(a, 1);
// [4, 1, 2, 3]

a;
// [4, 1, 2, 3]

var a = [1, 2, 3, 4];
array.rotate$(a, 2);
// [3, 4, 1, 2]

var a = [1, 2, 3, 4];
array.rotate$(a, -1);
// [2, 3, 4, 1]
```

### references

- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)
- [Collections.rotate(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))
