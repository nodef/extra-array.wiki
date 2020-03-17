Breaks array considering filter as separator.

```javascript
array.split(x, j, [i], [I]);
// x:   an array
// fn:  filter function (v, i, x)
// ths: this argument
// --> [...pieces]
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4, 5];
array.copyWithin(a, 3);
// [1, 2, 3, 1, 2]

array.copyWithin(a, 3, 1);
// [1, 2, 3, 2, 3]

array.copyWithin(a, 3, 1, 2);
// [1, 2, 3, 2, 5]
```

### references

- [Array.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
