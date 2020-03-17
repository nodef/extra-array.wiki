Checks if array contains an infix.

```javascript
array.isInfixOn(x, y, [fn], [ths]);
// x:   an array
// y:   infix?
// fn:  map function (v, i, x)
// ths: this argument
// --> true if infix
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
