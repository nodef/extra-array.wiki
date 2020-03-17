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

var a = [1, 2, 3, 4];
array.isInfix(a, [1, 2, 3]);
// true

array.isInfix(a, [2, 3]);
// true

array.isInfix(a, [3, 2]);
// false
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
