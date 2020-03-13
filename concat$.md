Appends arrays to the end.

```javascript
array.concat$(x, ...ys);
// x:  an array (updated)
// ys: arrays to append
```

```javascript
const array = require('extra-array');

var a = [1, 2];
array.concat$(a, [3,  4]);
// [1, 2, 3, 4]

a;
// [1, 2, 3, 4]

array.concat$(a, [5], [6]);
// [1, 2, 3, 4, 5, 6]

a;
// [1, 2, 3, 4, 5, 6]
```
