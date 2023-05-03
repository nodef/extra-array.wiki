Get values except first.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function tail(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

xarray.tail([1, 2, 3]);
// → [ 2, 3 ]

xarray.tail([1]);
// → []
```

<br>
<br>


## References

- [Data.List.tail() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail() : Lodash](https://lodash.com/docs/4.17.15#tail)


[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
