Gives values of an array not present in another.

```javascript
array.differenceOn(x, y, [fn], [ths]);
// x:   an array
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
 ```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.differenceOn(x, [2, 4]);
// [1, 3, 5]

array.differenceOn(x, [-2, -4]);
// [1, 2, 3, 4, 5]

array.differenceOn(x, [-2, -4], v => Math.abs(v));
// [1, 3, 5]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
