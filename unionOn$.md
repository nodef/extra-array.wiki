Gives union of first array with another.

```javascript
array.unionOn$(x, y, [fn], [ths]);
// x:   an array (updated)
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.unionOn$(x, [2, 3, 5]);
// [1, 2, 3, 4, 5]

x;
// [1, 2, 3, 4, 5]

var x = [1, 2, 3, 4];
array.unionOn$(x, [-2, -3, -5], v => Math.abs(v));
// [1, 2, 3, 4, -5]
```

### references

- [Data.List.unfoldr: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:unfoldr)
