Checks if array has a subsequence. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].<br>
> Similar: [subsequence], [subsequences], [isSubsequence].

```javascript
array.isSubsequenceOn(x, y, [fn], [ths]);
// x:   an array
// y:   subsequence?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isSubsequenceOn(x, [2, 4]);
// true

array.isSubsequenceOn(x, [-2, -4]);
// false

array.isSubsequenceOn(x, [-2, -4], v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[compare]: https://github.com/nodef/extra-array/wiki/isSubsequence
[map]: https://github.com/nodef/extra-array/wiki/isSubsequenceOn
[:running:]: https://npm.runkit.com/@extra-array/is-subsequence-on
[:package:]: https://www.npmjs.com/package/@extra-array/is-subsequence-on
[:moon:]: https://www.npmjs.com/package/@extra-array/is-subsequence-on.min
[:vhs:]: https://asciinema.org/a/319382
[subsequence]: https://github.com/nodef/extra-array/wiki/subsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[isSubsequence]: https://github.com/nodef/extra-array/wiki/isSubsequence
