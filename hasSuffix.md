Examine if array ends with a suffix.

> Similar: [randomSuffix], [suffixes], [hasSuffix].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
function hasSuffix(x, y, fc, fm)
// x:  an array
// y:  search suffix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.hasSuffix(x, [3, 4]);
// → true

xarray.hasSuffix(x, [-3, -4]);
// → false

xarray.hasSuffix(x, [-3, -4], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xarray.hasSuffix(x, [-3, -4], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSuffixOf() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [List-Extra.isSuffixOf() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)
- [String.prototype.endsWith() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with : @jonschlinkert](https://www.npmjs.com/package/ends-with)


[randomSuffix]: https://github.com/nodef/extra-array/wiki/randomSuffix
[suffixes]: https://github.com/nodef/extra-array/wiki/suffixes
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
