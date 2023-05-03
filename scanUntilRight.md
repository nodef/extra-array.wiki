Scan from right, until a test passes.

> Alternatives: [scanWhile], [scanWhileRight], [scanUntil], [scanUntilRight].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function scanUntilRight(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 1, 2, 2, 3, 3, 4, 4];
xarray.scanUntilRight(x, v => v % 3 === 0);
// → 6                     ^

xarray.scanUntilRight(x, v => v % 2 === 0);
// → 8                          ^

xarray.scanUntilRight(x, v => v % 6 === 0);
// → 0  ^
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch : @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch : @soldair](https://www.npmjs.com/package/binarysearch)


[scanWhile]: https://github.com/nodef/extra-array/wiki/scanWhile
[scanWhileRight]: https://github.com/nodef/extra-array/wiki/scanWhileRight
[scanUntil]: https://github.com/nodef/extra-array/wiki/scanUntil
[scanUntilRight]: https://github.com/nodef/extra-array/wiki/scanUntilRight
[search]: https://github.com/nodef/extra-array/wiki/search
[scan]: https://github.com/nodef/extra-array/wiki/scan
[find]: https://github.com/nodef/extra-array/wiki/find
