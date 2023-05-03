Find indices of values passing a test.

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchAll(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 2, 5];
xarray.searchAll(x, 2);
// → [ 1, 3 ] ^     ^

var x = [1, 2, 3, -2, 5];
xarray.searchAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, 3 ] ^      ^

xarray.searchAll(x, 2, null, v => Math.abs(v));
// → [ 1, 3 ] ^      ^
```

<br>
<br>


## References

- [List-Extra.elemIndices() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch : @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch : @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-array/wiki/search
[searchRight]: https://github.com/nodef/extra-array/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-array/wiki/searchAll
[scan]: https://github.com/nodef/extra-array/wiki/scan
[find]: https://github.com/nodef/extra-array/wiki/find
