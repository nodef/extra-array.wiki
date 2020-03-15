Moves part of array within.

```javascript
array.moveWithin$(x, j, [i], [I]);
// x: an array
// j: insert index
// i: delete start index (0)
// I: delete end index   (x.length)
// --> x
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
array.moveWithin$(a, 3);
// [1, 2, 3, 1, 2]

array.moveWithin$(a, 3, 1);
// [1, 2, 3, 2, 3]

array.moveWithin$(a, 3, 1, 2);
// [1, 2, 3, 2, 5]
```

### references

- [Array.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
