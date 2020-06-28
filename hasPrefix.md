Checks if array starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [prefix], [prefixes], [hasPrefix].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation].

```javascript
array.isPrefix(x, y, [fc], [fm]);
// x:  an array
// y:  prefix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.hasPrefix(x, [1, 2]);
// true

array.hasPrefix(x, [-1, -2]);
// false

array.hasPrefix(x, [-1, -2], (a, b) => Math.abs(a) - Math.abs(b));
// true

array.hasPrefix(x, [-1, -2], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [iterable-starts-with: @oprogramador](https://www.npmjs.com/package/iterable-starts-with)

