Discard values from right, while a test passes.

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
function dropWhileRight(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.dropWhileRight(x, v => v >= 3);
// → [ 1, 2 ]

xarray.dropWhileRight(x, v => v >= 4);
// → [ 1, 2, 3 ]
```

<br>
<br>


## References

- [Data.List.dropWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:dropWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[drop]: https://github.com/nodef/extra-array/wiki/drop
[dropRight]: https://github.com/nodef/extra-array/wiki/dropRight
[dropWhile]: https://github.com/nodef/extra-array/wiki/dropWhile
[dropWhileRight]: https://github.com/nodef/extra-array/wiki/dropWhileRight
[take]: https://github.com/nodef/extra-array/wiki/take
