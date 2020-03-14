Gets values except last.

```javascript
array.init(x);
// x: an array
// --> except last
```

```javascript
const array = require('extra-array');

array.init([1, 2, 3]);
// [1, 2]

array.init([1]);
// []
```

### references

- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)
