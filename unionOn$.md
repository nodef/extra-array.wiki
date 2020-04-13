Gives values present in any array. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
array.unionOn$(x, y, [fn], [ths]);
// x:   an array (updated)
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.unionOn$(x, [2, 3, 5]);
// [1, 2, 3, 4, 5]

x;
// [1, 2, 3, 4, 5]

var x = [1, 2, 3, 4];
array.unionOn$(x, [-2, -3, -5], v => Math.abs(v));
// [1, 2, 3, 4, -5]
```

### references

- [_.union(): lodash](https://lodash.com/docs/4.17.15#union)
- [Data.Set.union(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union(): Python](https://www.programiz.com/python-programming/methods/set/union)

[compare]: https://github.com/nodef/extra-array/wiki/union
[compare-update]: https://github.com/nodef/extra-array/wiki/union$
[map]: https://github.com/nodef/extra-array/wiki/unionOn
[map-update]: https://github.com/nodef/extra-array/wiki/unionOn$
[:running:]: https://npm.runkit.com/@extra-array/union-on-update
[:package:]: https://www.npmjs.com/package/@extra-array/union-on-update
[:moon:]: https://www.npmjs.com/package/@extra-array/union-on-update.min
[:vhs:]: https://asciinema.org/a/319443
