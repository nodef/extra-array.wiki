Finds rightmost value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [left], [right], [all].

```javascript
array.findRight(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.findRight(x, v => v % 2 == 0);
// 4              ^

array.findRight(x, v => v % 2 == 1);
// 5                 ^
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)

[left]: https://github.com/nodef/extra-array/wiki/find
[right]: https://github.com/nodef/extra-array/wiki/findRight
[all]: https://github.com/nodef/extra-array/wiki/filter
[:running:]: https://npm.runkit.com/@extra-array/find-right
[:package:]: https://www.npmjs.com/package/@extra-array/find-right
[:moon:]: https://www.npmjs.com/package/@extra-array/find-right.min
[:vhs:]: https://asciinema.org/a/319356
[:ledger:]: https://unpkg.com/@extra-array/find-right/
