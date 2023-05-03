Find first value passing a test.

> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function find(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.find(x, v => v % 2 == 0);
// → 2      ^

xarray.find(x, v => v % 2 == 1);
// → 1   ^
```

<br>
<br>


## References

- [Data.List.find() : Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find() : Sugar.js](https://sugarjs.com/docs/#/Array/find)


[find]: https://github.com/nodef/extra-array/wiki/find
[findRight]: https://github.com/nodef/extra-array/wiki/findRight
[findAll]: https://github.com/nodef/extra-array/wiki/findAll
[search]: https://github.com/nodef/extra-array/wiki/search
[scan]: https://github.com/nodef/extra-array/wiki/scan
