Gives values of an array present in another.

```javascript
array.intersection(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.intersection(x, [2, 3, 5]);
// [2, 3]

array.intersection(x, [-2, -3, -5], (a, b) => Math.abs(a) - Math.abs(b));
// [2, 3]
```

### references

- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)
