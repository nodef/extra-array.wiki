Examine if array contains an infix.

> Similar: [randomInfix], [infixes], [hasInfix], [searchInfix].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
function hasInfix(x, y, fc, fm)
// x:  an array
// y:  search infix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.hasInfix(x, [2, 3]);
// → true

xarray.hasInfix(x, [-2, -3]);
// → false

xarray.hasInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xarray.hasInfix(x, [-2, -3], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isInfixOf() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)


[randomInfix]: https://github.com/nodef/extra-array/wiki/randomInfix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[searchInfix]: https://github.com/nodef/extra-array/wiki/searchInfix
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
