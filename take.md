Keep first n values only.

> Alternatives: [take], [takeRight], [takeWhile], [takeWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
function take(x, n)
// x: an array
// n: number of values [1]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.take(x, 2);
// → [ 1, 2 ]

xarray.take(x, 3);
// → [ 1, 2, 3 ]
```

<br>
<br>


## References

- [Data.List.take() : Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.slice() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take() : Lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to() : Sugar.js](https://sugarjs.com/docs/#/Array/to)


[take]: https://github.com/nodef/extra-array/wiki/take
[takeWhile]: https://github.com/nodef/extra-array/wiki/takeWhile
[drop]: https://github.com/nodef/extra-array/wiki/drop
[takeRight]: https://github.com/nodef/extra-array/wiki/takeRight
[takeWhileRight]: https://github.com/nodef/extra-array/wiki/takeWhileRight
