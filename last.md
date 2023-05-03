Get last value.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function last(x, vd?)
// x:  an array
// vd: default value
```

```javascript
const xarray = require('extra-array');

xarray.last([1, 2, 3]);
// → 3

xarray.last([], -1);
// → -1
```

<br>
<br>


## References

- [Data.List.last() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:last)
- [_.last() : Lodash](https://lodash.com/docs/4.17.15#last)
- [Array.last() : Sugar.js](https://sugarjs.com/docs/#/Array/last)


[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
