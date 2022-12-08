Keep values at given indices.

> Alternatives: [filter], [filter$], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function filterAt(x, is)
// x:  an array
// is: indices
```

```javascript
const xarray = require('extra-array');

var x = [2, 4, 6, 8];
xarray.filterAt(x, [1, 2]);
// → [ 4, 6 ]

xarray.filterAt(x, [1, 3]);
// → [ 4, 8 ]
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))


[filter]: https://github.com/nodef/extra-array/wiki/filter
[filter$]: https://github.com/nodef/extra-array/wiki/filter$
[filterAt]: https://github.com/nodef/extra-array/wiki/filterAt
[map]: https://github.com/nodef/extra-array/wiki/map
[reject]: https://github.com/nodef/extra-array/wiki/reject
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[accumulate]: https://github.com/nodef/extra-array/wiki/accumulate
