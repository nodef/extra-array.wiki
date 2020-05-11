Checks if there are no duplicate values. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.isUniqueOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, -1, -2];
array.isUniqueOn(x);
// true

array.isUniqueOn(x, v => Math.abs(v));
// false
```

### references

- [Data.List.Unique.isUnique: Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq: @Richienb](https://www.npmjs.com/package/is-iterable-uniq)

[compare]: https://github.com/nodef/extra-array/wiki/isUnique
[map]: https://github.com/nodef/extra-array/wiki/isUniqueOn
[:running:]: https://npm.runkit.com/@extra-array/is-unique-on
[:package:]: https://www.npmjs.com/package/@extra-array/is-unique-on
[:moon:]: https://www.npmjs.com/package/@extra-array/is-unique-on.min
[:vhs:]: https://asciinema.org/a/319386
