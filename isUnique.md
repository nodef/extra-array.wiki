Examine if there are no duplicate values.

> Similar: [isUnique], [isDisjoint], [intersection].

<br>

```javascript
function isUnique(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, -1, -2];
xarray.isUnique(x);
// → true

xarray.isUnique(x, (a, b) => Math.abs(a) - Math.abs(b));
// → false

xarray.isUnique(x, null, v => Math.abs(v));
// → false
```

<br>
<br>


## References

- [Data.List.Unique.isUnique() : Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq : @Richienb](https://www.npmjs.com/package/is-iterable-uniq)


[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-array/wiki/isDisjoint
[intersection]: https://github.com/nodef/extra-array/wiki/intersection
