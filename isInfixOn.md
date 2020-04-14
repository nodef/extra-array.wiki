Checks if array contains an infix. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].<br>
> Similar: [infix], [infixes], [isInfix].

```javascript
array.isInfixOn(x, y, [fn], [ths]);
// x:   an array
// y:   infix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isInfixOn(x, [2, 3]);
// true

array.isInfixOn(x, [-2, -3]);
// false

array.isInfixOn(x, [-2, -3], v => Math.abs(v));
// true
```

### references

- [Data.List.isInfixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isInfix
[map]: https://github.com/nodef/extra-array/wiki/isInfixOn
[:running:]: https://npm.runkit.com/@extra-array/is-infix-on
[:package:]: https://www.npmjs.com/package/@extra-array/is-infix-on
[:moon:]: https://www.npmjs.com/package/@extra-array/is-infix-on.min
[:vhs:]: https://asciinema.org/a/319376
[infix]: https://github.com/nodef/extra-array/wiki/infix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[isInfix]: https://github.com/nodef/extra-array/wiki/isInfix
