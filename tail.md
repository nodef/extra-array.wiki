Gets values except first.

```javascript
array.tail(x);
// x: an array
// --> except first
```

```javascript
const array = require('extra-array');

array.tail([1, 2, 3]);
// [2, 3]

array.tail([1]);
// []
```

### references

- [Data.List.tail(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
