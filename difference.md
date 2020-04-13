Gives values of an array not present in another. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
array.difference(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.difference(x, [2, 4]);
// [1, 3, 5]

array.difference(x, [-2, -4]);
// [1, 2, 3, 4, 5]

array.difference(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// [1, 3, 5]
```

### references

- [Data.List.\\(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference(): Python](https://www.programiz.com/python-programming/methods/set/difference)

[compare]: https://github.com/nodef/extra-array/wiki/difference
[map]: https://github.com/nodef/extra-array/wiki/differenceOn
[:running:]: https://npm.runkit.com/@extra-array/difference
[:package:]: https://www.npmjs.com/package/@extra-array/difference
[:moon:]: https://www.npmjs.com/package/@extra-array/difference.min
[:vhs:]: https://asciinema.org/a/319347
