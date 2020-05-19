Checks if there are no duplicate values. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.isUnique(x, [fn]);
// x:  an array
// fn: compare function (a, b)
```
> :stopwatch: Compare function => O(n²).

```javascript
const array = require('extra-array');

var x = [1, 2, -1, -2];
array.isUnique(x);
// true

array.isUnique(x, (a, b) => Math.abs(a) - Math.abs(b));
// false

array.isUnique(x, null, v => Math.abs(v));
// false
```

### references

- [Data.List.Unique.isUnique: Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq: @Richienb](https://www.npmjs.com/package/is-iterable-uniq)

[compare]: https://github.com/nodef/extra-array/wiki/isUnique
[map]: https://github.com/nodef/extra-array/wiki/isUniqueOn
[:running:]: https://npm.runkit.com/@extra-array/is-unique
[:package:]: https://www.npmjs.com/package/@extra-array/is-unique
[:moon:]: https://www.npmjs.com/package/@extra-array/is-unique.min
[:vhs:]: https://asciinema.org/a/319385
