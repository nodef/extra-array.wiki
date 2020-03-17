Keeps similar values together and in order.

```javascript
array.group(x, [fn]);
// x:  an array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 2, -2, -2, 4];
array.group(x);
// [[1], [2, 2], [-2, -2], [4]]

array.group(x, (a, b) => Math.abs(a) - Math.abs(b));
// [[1], [2, 2, -2, -2], [4]]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
