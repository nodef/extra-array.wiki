Remove value at path in a nested array!

> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function removePath$(x, p)
// x: a nested array (updated!)
// p: path
```

```javascript
const xarray = require('extra-array');

var x = [[2, 4], 6, 8];
xarray.removePath$(x, [1], 60);
// → [ [ 2, 4 ], 8 ]

x;
// → [ [ 2, 4 ], 8 ]

xarray.removePath$(x, [0, 1], 40);
// → [ [ 2 ], 8 ]

xarray.removePath$(x, [0, 1, 2], 100);
// → [ [ 2 ], 8 ]  (path not present, no effect)
```

<br>
<br>


## References

- [ArrayList.get() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth() : Lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at() : Sugar.js](https://sugarjs.com/docs/#/Array/at)


[remove]: https://github.com/nodef/extra-array/wiki/remove
[remove$]: https://github.com/nodef/extra-array/wiki/remove$
[removePath$]: https://github.com/nodef/extra-array/wiki/removePath$
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
[setPath$]: https://github.com/nodef/extra-array/wiki/setPath$
[get]: https://github.com/nodef/extra-array/wiki/get
[set]: https://github.com/nodef/extra-array/wiki/set
