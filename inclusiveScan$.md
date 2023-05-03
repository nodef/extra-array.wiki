Perform inclusive prefix scan from left to right!

> Alternatives: [inclusiveScan], [inclusiveScan$].<br>
> Similar: [inclusiveScan], [exclusiveScan].

<br>

```javascript
function inclusiveScan$(x, fr, acc)
// x:   an array (updated!)
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.inclusiveScan$(x, (acc, v) => acc+v, 0);
// → [ 1, 3, 6, 10, 15 ]  (x modified!)

var x = [1, 2, 3, 4, 5];
xarray.inclusiveScan$(x, (acc, v) => acc+v, 10);
// → [ 11, 13, 16, 20, 25 ]  (x modified!)
```

<br>
<br>


## References

- [std::inclusive_scan() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/inclusive_scan)
- [std::partial_sum() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/partial_sum)
- [Data.List.scanl() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:scanl)
- [itertools.accumulate() : Python](https://docs.python.org/3/library/itertools.html#itertools.accumulate)


[exclusiveScan]: https://github.com/nodef/extra-array/wiki/exclusiveScan
[inclusiveScan]: https://github.com/nodef/extra-array/wiki/inclusiveScan
[inclusiveScan$]: https://github.com/nodef/extra-array/wiki/inclusiveScan$
