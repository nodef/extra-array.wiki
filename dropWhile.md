Discards values from left, while a test passes.
[:package:](https://www.npmjs.com/package/@extra-array/drop-while)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/drop-while)
[:vhs:](https://asciinema.org/a/332040)
[:moon:](https://www.npmjs.com/package/@extra-array/drop-while.min)
[:scroll:](https://unpkg.com/@extra-array/drop-while/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
array.dropWhile(x, ft);
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.dropWhile(x, v => v < 3);
// [ 3, 4, 5 ]

array.dropWhile(x, v => v < 4);
// [ 4, 5 ]
```

<br>
<br>


## References

- [Data.List.dropWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:dropWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.dropWhile: lodash](https://lodash.com/docs/4.17.15#dropWhile)

[drop]: https://github.com/nodef/extra-array/wiki/drop
[dropWhile]: https://github.com/nodef/extra-array/wiki/dropWhile
[take]: https://github.com/nodef/extra-array/wiki/take
[dropRight]: https://github.com/nodef/extra-array/wiki/dropRight
[dropWhileRight]: https://github.com/nodef/extra-array/wiki/dropWhileRight
