Set value at path in a nested array!

> Alternatives: [set], [set$], [setPath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function setPath$(x, p, v)
// x: a nested array (updated!)
// p: path
// v: value
```

```javascript
const xarray = require('extra-array');

var x = [[2, 4], 6, 8];
xarray.setPath$(x, [1], 60);
// → [ [ 2, 4 ], 60, 8 ]

x;
// → [ [ 2, 4 ], 60, 8 ]

xarray.setPath$(x, [0, 1], 40);
// → [ [ 2, 40 ], 60, 8 ]

xarray.setPath$(x, [0, 1, 2], 100);
// → [ [ 2, 40 ], 60, 8 ]  (path not present, no effect)
```

<br>
<br>


## References

- [ArrayList.get() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth() : Lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at() : Sugar.js](https://sugarjs.com/docs/#/Array/at)


[set]: https://github.com/nodef/extra-array/wiki/set
[set$]: https://github.com/nodef/extra-array/wiki/set$
[setPath$]: https://github.com/nodef/extra-array/wiki/setPath$
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
[removePath$]: https://github.com/nodef/extra-array/wiki/removePath$
[get]: https://github.com/nodef/extra-array/wiki/get
[remove]: https://github.com/nodef/extra-array/wiki/remove
