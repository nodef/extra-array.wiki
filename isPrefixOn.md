Checks if array starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].<br>
> Similar: [prefix], [prefixes], [isPrefix].

```javascript
array.isPrefixOn(x, y, [fn], [ths]);
// x:   an array
// y:   prefix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isPrefixOn(x, [1, 2]);
// true

array.isPrefixOn(x, [-1, -2]);
// false

array.isPrefixOn(x, [-1, -2], v => Math.abs(v));
// true
```

### references

- [Data.List.isPrefixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [String.prototype.startsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [array-starts-with: @oprogramador](https://www.npmjs.com/package/array-starts-with)
- [List-Extra.isPrefixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isPrefix
[map]: https://github.com/nodef/extra-array/wiki/isPrefixOn
[:running:]: https://npm.runkit.com/@extra-array/is-prefix-on
[:package:]: https://www.npmjs.com/package/@extra-array/is-prefix-on
[:moon:]: https://www.npmjs.com/package/@extra-array/is-prefix-on.min
[:vhs:]: https://asciinema.org/a/319380
[prefix]: https://github.com/nodef/extra-array/wiki/prefix
[prefixes]: https://github.com/nodef/extra-array/wiki/prefixes
[isPrefix]: https://github.com/nodef/extra-array/wiki/isPrefix
