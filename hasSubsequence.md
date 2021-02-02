Checks if array has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [subsequence], [subsequences], [hasSubsequence], [searchSubsequence].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPermutation], [hasPath].

<br>

```javascript
array.hasSubsequence(x, y, [fc], [fm]);
// x:  an array
// y:  subsequence?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4];
array.hasSubsequence(x, [2, 4]);
// true

array.hasSubsequence(x, [-2, -4]);
// false

array.hasSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true

array.hasSubsequence(x, [-2, -4], null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[subsequence]: https://github.com/nodef/extra-array/wiki/subsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[:running:]: https://npm.runkit.com/@extra-array/has-subsequence
[:vhs:]: https://asciinema.org/a/343742
[:package:]: https://www.npmjs.com/package/@extra-array/has-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-array/has-subsequence.min
[:ledger:]: https://unpkg.com/@extra-array/has-subsequence/
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
