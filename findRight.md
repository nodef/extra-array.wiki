Finds last value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
array.findRight(x, ft);
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.findRight(x, v => v % 2 == 0);
// 4              ^

array.findRight(x, v => v % 2 == 1);
// 5                 ^
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [_.findLastIndex: lodash](https://lodash.com/docs/4.17.15#findLastIndex)

[:running:]: https://npm.runkit.com/@extra-array/find-right
[:package:]: https://www.npmjs.com/package/@extra-array/find-right
[:moon:]: https://www.npmjs.com/package/@extra-array/find-right.min
[:ledger:]: https://unpkg.com/@extra-array/find-right/
[find]: https://github.com/nodef/extra-array/wiki/find
[findRight]: https://github.com/nodef/extra-array/wiki/findRight
[findIndex]: https://github.com/nodef/extra-array/wiki/findIndex
[:vhs:]: https://asciinema.org/a/332050
[findAll]: https://github.com/nodef/extra-array/wiki/findAll
[search]: https://github.com/nodef/extra-array/wiki/search
[scan]: https://github.com/nodef/extra-array/wiki/scan
