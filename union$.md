Gives union of first array with another.

```javascript
array.union$(x, y, [fn]);
// x:  an array (updated)
// y:  another array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.union$(x, [2, 3, 5]);
// [1, 2, 3, 4, 5]

x;
// [1, 2, 3, 4, 5]

var x = [1, 2, 3, 4];
array.union$(x, [-2, -3, -5], (a, b) => Math.abs(a) - Math.abs(b));
// [1, 2, 3, 4, -5]
```

### references

- [Data.List.unfoldr: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:unfoldr)
