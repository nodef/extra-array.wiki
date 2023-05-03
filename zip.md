Combine values from arrays.

> Similar: [cartesianProduct], [zip].

<br>

```javascript
function zip(xs, fm, fe, vd?)
// xs: arrays
// fm: map function (vs, i)
// fe: end function (dones) [some]
// vd: default value
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
var y = [4, 5];
xarray.zip([x, y]);
// → [ [ 1, 4 ], [ 2, 5 ] ] (shortest)

xarray.zip([x, y], ([a, b]) => a + b);
// → [ 5, 7 ]

xarray.zip([x, y], null, xarray.some);
// → [ [ 1, 4 ], [ 2, 5 ] ] (shortest)

xarray.zip([x, y], null, xarray.every, 0);
// → [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ] (longest)

xarray.zip([x, y], null, xarray.head, 0);
// → [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ] (first)
```

<br>
<br>


## References

- [Data.List.zipWith() : Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip() : Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest() : Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip() : Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip() : Lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith() : Lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip() : Sugar.js](https://sugarjs.com/docs/#/Array/zip)
- [std::inner_product() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/inner_product)


[cartesianProduct]: https://github.com/nodef/extra-array/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-array/wiki/zip
