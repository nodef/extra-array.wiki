Gives values of an array not present in another.

```javascript
array.difference(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.difference(x, [2, 4]);
// [1, 3, 5]

array.difference(x, [-2, -4]);
// [1, 2, 3, 4, 5]

array.difference(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// [1, 3, 5]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
