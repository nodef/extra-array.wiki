Remove duplicate values.

> Alternatives: [unique], [isUnique].

<br>

```javascript
function unique(x, fc, fm)
// x:  an array
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

> ⏱️ Compare function ⇒ O(n²).

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 2, 3];
xarray.unique(x);
// → [ 1, 2, 3, 4 ]

var x = [1, 2, 3, 4, -2, -3];
xarray.unique(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, 2, 3, 4 ]

xarray.unique(x, null, v => Math.abs(v));
// → [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Data.List.nub() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:nub)
- [List-Extra.unique() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#unique)
- [List-Extra.uniqueBy() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#uniqueBy)
- [_.uniq() : Lodash](https://lodash.com/docs/4.17.15#uniq)
- [_.uniqBy() : Lodash](https://lodash.com/docs/4.17.15#uniqBy)
- [_.uniqWith() : Lodash](https://lodash.com/docs/4.17.15#uniqWith)
- [Array.unique() : Sugar.js](https://sugarjs.com/docs/#/Array/unique)


[unique]: https://github.com/nodef/extra-array/wiki/unique
[isUnique]: https://github.com/nodef/extra-array/wiki/isUnique
