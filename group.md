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

- [Data.List.groupBy(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:groupBy)
