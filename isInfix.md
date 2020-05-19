Checks if array contains an infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].<br>
> Similar: [infix], [infixes], [isInfix].

```javascript
array.isInfix(x, y, [fc], [fm]);
// x:  an array
// y:  infix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isInfix(x, [2, 3]);
// true

array.isInfix(x, [-2, -3]);
// false

array.isInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// true

array.isInfix(x, [-2, -3], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isInfix
[map]: https://github.com/nodef/extra-array/wiki/isInfixOn
[:running:]: https://npm.runkit.com/@extra-array/is-infix
[:package:]: https://www.npmjs.com/package/@extra-array/is-infix
[:moon:]: https://www.npmjs.com/package/@extra-array/is-infix.min
[:vhs:]: https://asciinema.org/a/319375
[infix]: https://github.com/nodef/extra-array/wiki/infix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[isInfix]: https://github.com/nodef/extra-array/wiki/isInfix
[:ledger:]: https://unpkg.com/@extra-array/is-infix/
