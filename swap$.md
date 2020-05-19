Exchanges two values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [swap], [swap$].

```javascript
array.swap$(x, i, j);
// x: an array (updated)
// i: an index
// j: another index
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.swap$(x, 0, 1);
// [ 2, 1, 3, 4 ]

x;
// [ 2, 1, 3, 4 ]

var x = [1, 2, 3, 4];
array.swap$(x, 0, 3);
// [ 4, 2, 3, 1 ]
```

### references

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)

[default]: https://github.com/nodef/extra-array/wiki/swap
[update]: https://github.com/nodef/extra-array/wiki/swap$
[:running:]: https://npm.runkit.com/@extra-array/swap-update
[:package:]: https://www.npmjs.com/package/@extra-array/swap-update
[:moon:]: https://www.npmjs.com/package/@extra-array/swap-update.min
[:vhs:]: https://asciinema.org/a/319438
[:ledger:]: https://unpkg.com/@extra-array/swap-update/
[swap]: https://github.com/nodef/extra-array/wiki/swap
[swap$]: https://github.com/nodef/extra-array/wiki/swap$
