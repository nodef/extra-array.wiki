Counts occurrences of a value.

```javascript
array.countOn(x, v, [fn], [ths]);
// x:   an array
// v:   value
// fn:  map function (v, i, x)
// ths: this argument
// --> occurrences
```

```javascript
const array = require('extra-array');

var x = [1, 1, 2, 2, 4];
array.countOn(a, 2);
// 3

array.countOn(x, 3, (a, b) => a < b);
// 4
```

### references

- [count-array-values: @zeke](https://www.npmjs.com/package/count-array-values)
