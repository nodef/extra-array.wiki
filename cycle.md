Obtain values that cycle through array.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function cycle(x, i, n)
// x: an array
// i: begin index [0]
// n: number of values [|x|]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.cycle(x, 0, 2);
// → [ 1, 2 ]

xarray.cycle(x, 0, 4);
// → [ 1, 2, 3, 1 ]

xarray.cycle(x, 1, 6);
// → [ 2, 3, 1, 2, 3, 1 ]
```

<br>
<br>


## References

- [List-Extra.cycle() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#cycle)
- [Data.List.cycle() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:cycle)


[repeat]: https://github.com/nodef/extra-array/wiki/repeat
[cycle]: https://github.com/nodef/extra-array/wiki/cycle
[rotate]: https://github.com/nodef/extra-array/wiki/rotate
[reverse]: https://github.com/nodef/extra-array/wiki/reverse
