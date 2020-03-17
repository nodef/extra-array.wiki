Removes duplicate elements.

```javascript
array.unique(x, [fn]);
// x:  an array
// fn: compare function (a, b)
// --> unique values
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 2, 3];
array.unique(x);
// [1, 2, 3, 4]

var x = [1, 2, 3, 4, -2, -3];
array.unique(x, (a, b) => Math.abs(a) - Math.abs(b));
// [1, 2, 3, 4]
```

### references

- [Data.List.unfoldr: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:unfoldr)
