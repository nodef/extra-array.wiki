Keep similar values together and in order.

> Similar: [cut], [split], [group].

<br>

```javascript
function group(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 2, -2, -2, 4];
xarray.group(x);
// → [ [ 1 ], [ 2, 2 ], [ -2, -2 ], [ 4 ] ]

xarray.group(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ [ 1 ], [ 2, 2, -2, -2 ], [ 4 ] ]

xarray.group(x, null, v => Math.abs(v));
// → [ [ 1 ], [ 2, 2, -2, -2 ], [ 4 ] ]
```

<br>
<br>


## References

- [Data.List.groupBy() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:groupBy)
- [List-Extra.group() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#group)
- [List-Extra.groupWhile() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupWhile)


[group]: https://github.com/nodef/extra-array/wiki/group
[cut]: https://github.com/nodef/extra-array/wiki/cut
[split]: https://github.com/nodef/extra-array/wiki/split
