Counts values which satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [count], [countAs].<br>
> Similar: [count], [partition].

<br>

```javascript
array.count(x, ft);
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const array = require("extra-array");

var x = [1, 1, 2, 2, 4];
array.count(x, v => v % 2 === 1);
// 2

array.count(x, v => v % 2 === 0);
// 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-array/count
[:package:]: https://www.npmjs.com/package/@extra-array/count
[:moon:]: https://www.npmjs.com/package/@extra-array/count.min
[:ledger:]: https://unpkg.com/@extra-array/count/
[count]: https://github.com/nodef/extra-array/wiki/count
[countAs]: https://github.com/nodef/extra-array/wiki/countAs
[:vhs:]: https://asciinema.org/a/332033
[partition]: https://github.com/nodef/extra-array/wiki/partition
