Keeps similar values together and in order.

```javascript
array.groupOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 2, -2, -2, 4];
array.groupOn(x);
// [[1], [2, 2], [-2, -2], [4]]

array.groupOn(x, v => Math.abs(v));
// [[1], [2, 2, -2, -2], [4]]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
