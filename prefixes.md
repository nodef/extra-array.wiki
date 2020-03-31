Lists all possible prefixes.

```javascript
array.prefixes(x, [n]);
// x: an array
// n: number of values (-1 => any)
// --> ...prefixes
```

```javascript
const array = require('extra-array');

[...array.prefixes([1, 2])];
// [ [], [ 1 ], [ 1, 2 ] ]

[...array.prefixes([1, 2, 3])];
// [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ] ]
```

### references

- [Data.List.inits(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:inits)
