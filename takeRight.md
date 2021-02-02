Keeps last n values only.
[:package:](https://www.npmjs.com/package/@extra-array/take-right)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/take-right)
[:vhs:](https://asciinema.org/a/339836)
[:moon:](https://www.npmjs.com/package/@extra-array/take-right.min)
[:scroll:](https://unpkg.com/@extra-array/take-right/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Alternatives: [take], [takeRight], [takeWhile], [takeWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
array.takeRight(x, [n]);
// x: an array
// n: number of values (1)
```

```javascript
const array = require("extra-array");

var x = [1, 2, 3, 4, 5];
array.takeRight(x, 2);
// [ 4, 5 ]

array.takeRight(x, 3);
// [ 3, 4, 5 ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[take]: https://github.com/nodef/extra-array/wiki/take
[takeRight]: https://github.com/nodef/extra-array/wiki/takeRight
[takeWhile]: https://github.com/nodef/extra-array/wiki/takeWhile
[takeWhileRight]: https://github.com/nodef/extra-array/wiki/takeWhileRight
[drop]: https://github.com/nodef/extra-array/wiki/drop
