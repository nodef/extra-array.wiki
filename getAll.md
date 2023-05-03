Get values at indices.

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getAll(x, is)
// x:  an array
// is: indices
```

```javascript
const xarray = require('extra-array');

var x = [2, 4, 6, 8];
xarray.getAll(x, [1, 2]);
// → [ 4, 6 ]

xarray.getAll(x, [1, 3]);
// → [ 4, 8 ]
```

<br>
<br>


## References

- [ArrayList.get() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))


[get]: https://github.com/nodef/extra-array/wiki/get
[getAll]: https://github.com/nodef/extra-array/wiki/getAll
[set]: https://github.com/nodef/extra-array/wiki/set
[remove]: https://github.com/nodef/extra-array/wiki/remove
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
