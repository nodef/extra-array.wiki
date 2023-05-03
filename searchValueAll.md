Find indices of value.

> Alternatives: [searchValue], [searchValueRight], [searchValueAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchValueAll(x, v, fc, fm)
// x:  an array
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 2, 5];
xarray.searchValueAll(x, 2);
// → [ 1, 3 ] ^     ^

var x = [1, 2, 3, -2, 5];
xarray.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, 3 ] ^      ^

xarray.searchValueAll(x, 2, null, v => Math.abs(v));
// → [ 1, 3 ] ^      ^
```

<br>
<br>


## References

- [List-Extra.elemIndices() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch : @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch : @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-array/wiki/searchValue
[searchValueRight]: https://github.com/nodef/extra-array/wiki/searchValueRight
[searchValueAll]: https://github.com/nodef/extra-array/wiki/searchValueAll
[search]: https://github.com/nodef/extra-array/wiki/search
[scan]: https://github.com/nodef/extra-array/wiki/scan
[find]: https://github.com/nodef/extra-array/wiki/find
