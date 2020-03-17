Checks if arrays have no value in common.

```javascript
array.isDisjointOn(x, y, [fn], [ths]);
// x:   an array
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
// --> true if disjoint
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isDisjointOn(x, [2, 5]);
// false

array.isDisjointOn(x, [-2, -5]);
// true

array.isDisjointOn(x, [-2, -5], v => Math.abs(v));
// false
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
