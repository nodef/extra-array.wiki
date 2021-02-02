Finds index of last value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
array.searchRight(x, ft);
// x:  an array
// ft: test function (v, i, x)
// --> index of value, -1 if not found
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 2, 5];
array.searchRight(x, 2);
// 3              ^

var x = [1, 2, 3, -2, 5];
array.searchRight(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 3               ^

array.searchRight(x, 2, null, v => Math.abs(v));
// 3               ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-array/search-right
[:package:]: https://www.npmjs.com/package/@extra-array/search-right
[:moon:]: https://www.npmjs.com/package/@extra-array/search-right.min
[:ledger:]: https://unpkg.com/@extra-array/search-right/
[search]: https://github.com/nodef/extra-array/wiki/search
[searchRight]: https://github.com/nodef/extra-array/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-array/wiki/searchAll
[:vhs:]: https://asciinema.org/a/332124
[scan]: https://github.com/nodef/extra-array/wiki/scan
[find]: https://github.com/nodef/extra-array/wiki/find
