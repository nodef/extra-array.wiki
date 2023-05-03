Discard values at given indices.

> Alternatives: [reject], [reject$], [rejectAt].<br>
> Similar: [map], [filter], [reject], [reduce].

<br>

```javascript
function rejectAt(x, is)
// x:  an array
// is: indices
```

```javascript
const xarray = require('extra-array');

var x = [2, 4, 6, 8];
xarray.rejectAt(x, [1, 2]);
// → [ 2, 8 ]

xarray.rejectAt(x, [1, 3]);
// → [ 2, 6 ]
```


[reject]: https://github.com/nodef/extra-array/wiki/reject
[reject$]: https://github.com/nodef/extra-array/wiki/reject$
[rejectAt]: https://github.com/nodef/extra-array/wiki/rejectAt
[map]: https://github.com/nodef/extra-array/wiki/map
[filter]: https://github.com/nodef/extra-array/wiki/filter
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
