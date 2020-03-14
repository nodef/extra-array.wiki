Removes or replaces existing values.

```javascript
array.splice(x, i, [n], ...vs);
// x:  an array
// i:  remove index
// n:  no. of values to remove
// vs: values to insert
// --> [0->i, vs, i+n->I]
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
array.splice(a, 2);
// [1, 2]

array.splice(a, 2, 2);
// [1, 2, 5];

array.splice(a, 2, 2, 30, 40);
// [1, 2, 30, 40, 5];
```

### references

- [Array.prototype.splice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
