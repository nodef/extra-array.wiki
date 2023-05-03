Examine if array has a permutation.

> Similar: [randomPermutation], [permutations], [hasPermutation].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
function hasPermutation(x, y, fc, fm)
// x:  an array
// y:  search permutation
// fc: map function (v, i, x)
// fm: compare function (a, b)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.hasPermutation(x, [4, 3, 2, 1]);
// → true

xarray.hasPermutation(x, [3, -1, -2, 4]);
// → false

xarray.hasPermutation(x, [3, -1, -2, 4], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xarray.hasPermutation(x, [3, -1, -2, 4], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.permutations() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)
- [List-Extra.isPermutationOf() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPermutationOf)


[randomPermutation]: https://github.com/nodef/extra-array/wiki/randomPermutation
[permutations]: https://github.com/nodef/extra-array/wiki/permutations
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
