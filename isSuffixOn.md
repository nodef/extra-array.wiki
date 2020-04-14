Checks if array ends with a suffix. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].<br>
> Similar: [suffix], [suffixes], [isSuffix].

```javascript
array.isSuffixOn(x, y, [fn], [ths]);
// x:   an array
// y:   suffix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isSuffixOn(x, [3, 4]);
// true

array.isSuffixOn(x, [-3, -4]);
// false

array.isSuffixOn(x, [-3, -4], v => Math.abs(v));
// true
```

### references

- [Data.List.isSuffixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [String.prototype.endsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)
- [List-Extra.isSuffixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isSuffix
[map]: https://github.com/nodef/extra-array/wiki/isSuffixOn
[:running:]: https://npm.runkit.com/@extra-array/is-suffix-on
[:package:]: https://www.npmjs.com/package/@extra-array/is-suffix-on
[:moon:]: https://www.npmjs.com/package/@extra-array/is-suffix-on.min
[:vhs:]: https://asciinema.org/a/319384
[suffix]: https://github.com/nodef/extra-array/wiki/suffix
[suffixes]: https://github.com/nodef/extra-array/wiki/suffixes
[isSuffix]: https://github.com/nodef/extra-array/wiki/isSuffix
