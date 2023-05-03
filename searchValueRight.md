Find last index of a value.

> Alternatives: [searchValue], [searchValueRight], [searchValueAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchValueRight(x, v, fc, fm)
// x:  an array
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 2, 5];
xarray.searchValueRight(x, 2);
// → 3              ^

var x = [1, 2, 3, -2, 5];
xarray.searchValueRight(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// → 3               ^

xarray.searchValueRight(x, 2, null, v => Math.abs(v));
// → 3               ^
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch : @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch : @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-array/wiki/searchValue
[searchValueRight]: https://github.com/nodef/extra-array/wiki/searchValueRight
[searchValueAll]: https://github.com/nodef/extra-array/wiki/searchValueAll
[search]: https://github.com/nodef/extra-array/wiki/search
[scan]: https://github.com/nodef/extra-array/wiki/scan
[find]: https://github.com/nodef/extra-array/wiki/find
