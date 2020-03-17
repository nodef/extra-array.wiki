Gives values of an array present in another.

```javascript
array.intersectionOn(x, y, [fn], [ths]);
// x:   an array
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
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
