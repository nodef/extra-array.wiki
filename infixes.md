Lists all possible infixes.

```javascript
array.infixes(x);
// x: an array
// --> ...infixes
```

```javascript
const array = require('extra-array');

[...array.prefixes([1, 2])];
// [ [], [ 1 ], [ 1, 2 ] ]

[...array.prefixes([1, 2, 3])];
// [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ] ]
```

### references

- [Data.List.infixes: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:infixes)
