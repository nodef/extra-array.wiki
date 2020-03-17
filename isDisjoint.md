Checks if arrays have no value in common.

```javascript
array.isDisjoint(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
// --> true if disjoint
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isDisjoint(x, [2, 5]);
// false

array.isDisjoint(x, [-2, -5]);
// true

array.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// false
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
