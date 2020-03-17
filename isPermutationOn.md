Checks if array has a permutation.

```javascript
array.isPermutationOn(x, y, [fn], [ths]);
// x:   an array
// y:   permutation?
// fn:  map function (v, i, x)
// ths: this argument
// --> true if permutation
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.isPermutation(a, [4, 3, 2, 1]);
// true

array.isPermutation(a, [3, 1, 2, 4]);
// true

array.isPermutation(a, [3, 1, 2, 40]);
// false
```

### references

- [Data.List.permutations: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)
