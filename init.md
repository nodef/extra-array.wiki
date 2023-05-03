Get values except last.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function init(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

xarray.init([1, 2, 3]);
// → [ 1, 2 ]

xarray.init([1]);
// → []
```

<br>
<br>


## References

- [Data.List.init() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)
- [_.initial() : Lodash](https://lodash.com/docs/4.17.15#initial)


[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
