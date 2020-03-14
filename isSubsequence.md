Checks if array has a subsequence.

```javascript
array.isSubsequence(x, y);
// x: an array
// y: subsequence?
// --> true if subsequence
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.isSubsequence(a, [2, 3, 4]);
// true

array.isSubsequence(a, [2, 3]);
// true

array.isSubsequence(a, [3, 2]);
// false
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
