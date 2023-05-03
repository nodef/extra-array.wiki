Find first index of a subsequence.

> Similar: [randomSubsequence], [subsequences], [hasSubsequence], [searchSubsequence].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation].

<br>

```javascript
function searchSubsequence(x, y, fc, fm)
// x:  an array
// y:  search subsequence
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.searchSubsequence(x, [2, 4]);
// → 1

xarray.searchSubsequence(x, [-2, -4]);
// → -1

xarray.searchSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// → 1

xarray.searchSubsequence(x, [-2, -4], null, v => Math.abs(v));
// → 1
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[randomSubsequence]: https://github.com/nodef/extra-array/wiki/randomSubsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
