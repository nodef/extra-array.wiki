Examine if array starts with a prefix.

> Similar: [randomPrefix], [prefixes], [hasPrefix].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
function hasPrefix(x, y, fc, fm)
// x:  an array
// y:  search prefix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.hasPrefix(x, [1, 2]);
// → true

xarray.hasPrefix(x, [-1, -2]);
// → false

xarray.hasPrefix(x, [-1, -2], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xarray.hasPrefix(x, [-1, -2], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isPrefixOf() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [iterable-starts-with : @oprogramador](https://www.npmjs.com/package/iterable-starts-with)


[randomPrefix]: https://github.com/nodef/extra-array/wiki/randomPrefix
[prefixes]: https://github.com/nodef/extra-array/wiki/prefixes
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
