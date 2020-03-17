Checks if array has a subsequence.

```javascript
array.isSubsequence(x, y, [fn]);
// x:  an array
// y:  subsequence?
// fn: compare function (a, b)
// --> true if subsequence
```

```javascript
const array = require('extra-array');

var a = [1, 2, 3, 4];
array.isSubsequence(a, [2, 3, 4]);
// true

array.isSubsequence(a, [2, 4]);
// true

array.isSubsequence(a, [4, 2]);
// false
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
