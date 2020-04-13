Removes duplicate values. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.uniqueOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 2, 3];
array.uniqueOn(x);
// [1, 2, 3, 4]

var x = [1, 2, 3, 4, -2, -3];
array.uniqueOn(x, v => Math.abs(v));
// [1, 2, 3, 4]
```

### references

- [_.uniq(): lodash](https://lodash.com/docs/4.17.15#uniq)
- [Data.List.nub(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:nub)
- [List-Extra.unique(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#unique)
- [List-Extra.uniqueBy(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#uniqueBy)

[compare]: https://github.com/nodef/extra-array/wiki/unique
[map]: https://github.com/nodef/extra-array/wiki/uniqueOn
[:running:]: https://npm.runkit.com/@extra-array/unique-on
[:package:]: https://www.npmjs.com/package/@extra-array/unique-on
[:moon:]: https://www.npmjs.com/package/@extra-array/unique-on.min
[:vhs:]: https://asciinema.org/a/319446
