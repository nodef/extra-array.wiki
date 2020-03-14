Fills with given value.

```javascript
array.fill(x, v, [i], [I]);
// x: an array
// v: value
// i: start index (0)
// I: end index (x.length-1)
// --> [0->i, vs, i+n->I]
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.fill(a, 2);
// [2, 2, 2, 2]

array.fill(a, 2, 1);
// [1, 2, 2, 2];

array.fill(a, 2, 1, 3);
// [1, 2, 2, 4];
```

### references

- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
- [Array.prototype.fill(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
