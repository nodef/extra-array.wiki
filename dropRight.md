Discards last n values only.
[:package:](https://www.npmjs.com/package/@extra-array/drop-right)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/drop-right)
[:vhs:](https://asciinema.org/a/339737)
[:moon:](https://www.npmjs.com/package/@extra-array/drop-right.min)
[:scroll:](https://unpkg.com/@extra-array/drop-right/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
array.dropRight(x, [n]);
// x: an array
// n: number of values (1)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.dropRight(x, 2);
// [ 1, 2, 3 ]

array.dropRight(x, 3);
// [ 1, 2 ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[drop]: https://github.com/nodef/extra-array/wiki/drop
[dropRight]: https://github.com/nodef/extra-array/wiki/dropRight
[dropWhile]: https://github.com/nodef/extra-array/wiki/dropWhile
[dropWhileRight]: https://github.com/nodef/extra-array/wiki/dropWhileRight
[take]: https://github.com/nodef/extra-array/wiki/take
