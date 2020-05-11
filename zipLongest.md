Combines values from arrays. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [zip], [zipLongest].

```javascript
array.zipLongest(xs, vd, [fn], [ths]);
// xs:  arrays
// vd:  default value
// fn:  map function (vs, i, xs)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
var y = [4, 5];
array.zipLongest([x, y], 0);
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ]

array.zipLongest([x, y], 0, ([a, b]) => a + b);
// [ 5, 7, 3 ]
```

### references

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)

[:running:]: https://npm.runkit.com/@extra-array/zip-longest
[:vhs:]: https://asciinema.org/a/329096
[:package:]: https://www.npmjs.com/package/@extra-array/zip-longest
[:moon:]: https://www.npmjs.com/package/@extra-array/zip-longest.min
